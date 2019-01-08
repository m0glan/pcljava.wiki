# Point-Cloud Library for Java - Developer's Guide

This guide seeks to provide all the necessary information necessary to compile and extend the `pcl-java` library.
## Requirements
- Java Development Kit 8
- Maven
- Nexus Repository Manager
- Point-Cloud Library and dependencies
- CMake
- Python 3.X
## Setup
### Point-Cloud Library and dependencies
The project is based on [version 1.8.1 of the Point-Cloud Library](https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.8.1).
#### Windows
The organisation behind PCL provides Windows binaries that can be found on the link above. One problem that you may run into when installing the Windows version is that the path to PCL and dependencies may be too long to automatically be added. Make sure sure your `PATH` environment variable contains something like:

```
C:\Program Files\PCL 1.8.1\bin
C:\Program Files\PCL 1.8.1\3rdParty\Boost\lib
C:\Program Files\PCL 1.8.1\3rdParty\FLANN\bin
C:\Program Files\PCL 1.8.1\3rdParty\Qhull\bin
C:\Program Files\PCL 1.8.1\3rdParty\VTK\bin
C:\Program Files\OpenNI2\Redist
```

#### Ubuntu 18.04 LTS
To install PCL, open a terminal and run:
```bash
sudo apt install libpcl-dev
``` 

### PCL Java
Before going further, you need to clone the `pcl-java` project:

`git clone https://github.com/vmoglan/pcl-java.git && cd pcl-java`

## Extending the project
### Project structure
On the Java side of things, every object that provides an interface for a native PCL object inherits from the `com.movlad.pcl.nat.NativeObject`; the most important methods provided by this class are `alloc()` and `dispose()` which allocate and free the memory for a PCL object on the native side (read the [documentation](https://vmoglan.github.io/pcl-java/) for more information). Here is how to use such an object:
```java
Point3d point = new Point3d();

point.create(); // allocate memory on the native side
point.setZ(-5.0f); // do whatever you have to do
point.dispose(); // free the memory on the native side
```
### Java Native Interface
#### Writing the Java code
First, create your Java interface for the native PCL object; consider the following example:
```java
package com.movlad.pcl;

public class MyNativeObjectWrapper extends NativeObject {
	@Override
	protected native void alloc();
	
	@Override
	public native void dispose();

        /**
         * Method that is called on the native side
         */
        public native void methodOne(int paramOne);
}
```
#### Generating the native header
Once you have added your file to the project, you can generate the `.class` files using maven with the `mvn compile` command; the compiled classes can be found in the `target/classes` directory. To generate the `.h` file for your wrapper class, from the project root directory directory run:

```
javah -d src/main/c/ -classpath target/classes/ com.movlad.pcl.MyNativeObjectWrapper
```

The file `com_movlad_pcl_MyNativeObjectWrapper.h` is now placed in `src/main/c` and contains the headers for all the native methods that have been declared in the Java code (_i.e._ `JNIEXPORT void JNICALL Java_com_movlad_pcl_Point2d_alloc(JNIEnv *, jobject);`).

#### Writing the source file
Create a `com_movlad_pcl_MyNativeObjectWrapper.cpp` file in `src/main/c/` and, and implement the `.h` functions within it. Notice how, for each method, the first two parameters are of type `JNIEnv *` and `jobject` types respectively.

- `JNIEnv *` - a pointer to the current JNI environment
- `jobject` - the Java object which the C++ is linked to

These are all the requirements for us to handle C++ objects using the Java code. Let's take a look at implementing the `Java_com_movlad_pcl_MyNativeObjectWrapper_alloc()` and `Java_com_movlad_pcl_MyNativeObjectWrapper_dispose()` methods. Because some PCL structures use smart pointers (which Java has no hand on directly), the use of a smart pointer wrapper is necessary (see `sptr_wrapper.h`). This means that there are two ways of allocating native structures, depending on whether or not they implement a smart pointer:
<details><summary>allocation for structures without smart pointer</summary>
<p>

```cpp
#include "com_movlad_pcl_Point2d.h"
#include "handle.h" // contains the definition for the set_handle and get_handle functions

#include <pcl/point_types.h> // contains the definition for the pcl::PointXY struct

void Java_com_movlad_pcl_Point2d_alloc
(JNIEnv *env, jobject obj)
{
	pcl::PointXY *pointPtr = new pcl::PointXY(); // dynamically allocating memory for a pcl::PointXY

	set_handle(env, obj, pointPtr); // associating its address (pointer) to the Java object
}

void Java_com_movlad_pcl_Point2d_dispose
(JNIEnv *env, jobject obj)
{
	pcl::PointXY *pointPtr = get_handle<pcl::PointXY>(env, obj); // retreiving the pointer to the point

	delete pointPtr; // freeing memory

	set_handle<pcl::PointXY>(env, obj, nullptr); // associating address 0 to the Java object
}
```
To handle a newly created native pointer, its handle (the memory address that it contains cast as a `long`) needs to be retrieved:
```cpp
void Java_com_movlad_pcl_Point2d_setX
(JNIEnv *env, jobject obj, jfloat x)
{
	get_handle<pcl::PointXY>(env, obj)->x = x;
}
```

</p>
</details>

<details><summary>allocation for structures with smart pointer</summary>
<p>

```cpp
#include "com_movlad_pcl_PointCloud3d.h"

/**
 * Contains the smart pointer wrapper class used to ensure that the native
 * object is not automatically freed as long as it is required in the Java 
 * program.
 */
#include "sptr_wrapper.h"

#include <pcl/point_cloud.h>
#include <pcl/point_types.h>

void Java_com_movlad_pcl_PointCloud3d_alloc(JNIEnv *env, jobject obj)
{
        // creating a pointer to a smart pointer wrapper
	sptr_wrapper<pcl::PointCloud<pcl::PointXYZRGB>> *cloudPtrWrapper =
		new sptr_wrapper<pcl::PointCloud<pcl::PointXYZRGB>>();

        // associating it to the Java object
	cloudPtrWrapper->instantiate(env, obj);
}

void Java_com_movlad_pcl_PointCloud3d_dispose
(JNIEnv *env, jobject obj)
{
	sptr_wrapper<pcl::PointCloud<pcl::PointXYZRGB>>::dispose(env, obj);
}
```
To handle  the object referenced by the smart pointer:
```cpp
void Java_com_movlad_pcl_PointCloud3d_clear(JNIEnv *env, jobject obj)
{
	pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloudPtr 
        	= sptr_wrapper<pcl::PointCloud<pcl::PointXYZRGB>>::get_sptr(env, obj);

	cloudPtr->clear();
}
```

</p>
</details>

For more information on the handle methods and the smart pointer wrapper check [Wrapping a C++ with JNI](https://thebreakfastpost.com/2012/01/23/wrapping-a-c-library-with-jni-part-1/) and [A C++ Smart Pointer wrapper for use with JNI](http://www.studiofuga.com/2017/03/10/a-c-smart-pointer-wrapper-for-use-with-jni/).

### Building and testing the project
With all the new sources created, use CMake to generate a `Makefile` (Unix-based operating systems) or a Visual Studio project (Windows). You can now compile the project according to your platform. In order to be able to use this shared library as a dependency for your new version of `pcl-java`, you need to package it as a `.jar` and upload the `.jar` as a maven artifact to a local or remote repository. The artifact **must** have the following attributes:

```xml
<groupId>com.movlad.pcl-java</groupId>
<artifactId>natives</artifactId>
<version>${project.version}</version> <!-- e.g. 0.5.0 -->
<classifier>natives-all</classifier>
```
Read the [Nexus OSS Guide](https://github.com/vmoglan/pcl-java/wiki/Nexus-OSS-Setup) for information on how to host your own local Maven repository and upload `pcl-java` artifacts to it. Once your project and artifacts are up-to-date, in the project's root folder run `mvn clean test`.