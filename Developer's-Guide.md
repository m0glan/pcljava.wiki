This guide seeks to provide all the necessary information necessary to compile and extend the `pcl-java` library.
# Requirements
- Java Development Kit 8
- Maven
- Nexus Repository Manager
- Point-Cloud Library and dependencies
- CMake
- Python 3.X
# Setup
## Point-Cloud Library and dependencies
The project is based on [version 1.8.1 of the Point-Cloud Library](https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.8.1).
### Windows
The organisation behind PCL provide Windows binaries that can be found on the link above. One problem that you may run into when installing the version for Windows is that the path for OpenNI may be too long to be automatically added by the installation wizard to the system path; in this case you have to manually add it.
### Ubuntu
You need to compile the library from source on Ubuntu. First, install the following dependencies:
- Eigen 3
- Flann 1.9.1
- Boost
- VTK 8.0.1
- OpenNI and OpenNI2

Once these libraries are installed, download the source code that can be found on the link above and follow the instructions [here](http://pointclouds.org/documentation/tutorials/compiling_pcl_posix.php) to compile the PCL library using CMake.
## PCL Java
First, clone the `pcl-java` project:

`git clone https://github.com/vmoglan/pcl-java.git && cd pcl-java/pcl-java-all`

The project already contains all the necessary binaries in the `lib/natives/` folder  (you can track platforms that are currently supported [here](https://github.com/vmoglan/pcl-java/issues/7)); more on how to use those later.
# Extending the project
## Project structure
On the Java side of things, every object that provides an interface for a native PCL object inherits from the `com.movlad.pcl.nat.NativeObject`; the most important methods provided by this class are `alloc()` and `dispose()` which allocate and free the memory for a PCL object on the native side (read the documentation for more information). Here is how to use such an object:
```
Point3d point = new Point3d();

point.create(); // allocate memory on the native side
point.setZ(-5.0f); // do whatever you have to do
point.dispose(); // free the memory on the native side
```
## Implementing an interface for a native structure
### Writing the Java code
First, create your Java interface for the native PCL object; consider the following example:
```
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
### Generating the C headers
Once you have added your file to the project, while in the `pcl-java-all/` directory that can be found in the `pcl-java` root directory, you can generate the `.class` files using maven with the `mvn compile` command; the compiled classes can be found in `pcl-java-all/target/classes`. To generate the `.h` file for your wrapper class, from the `pcl-java-all/` directory:

`javah -d src/main/c/ -classpath target/classes/ com.movlad.pcl.MyNativeObjectWrapper`

The file `com_movlad_pcl_MyNativeObjectWrapper.h` is now placed in `pcl-java-all/src/main/c` and contains the headers for all the native methods that have been declared in the Java code (_i.e._ `JNIEXPORT void JNICALL Java_com_movlad_pcl_Point2d_alloc(JNIEnv *, jobject);`).

### Writing the .CPP file
Create a `com_movlad_pcl_MyNativeObjectWrapper.cpp` file within `pcl-java-all/src/main/c/` and, in that file, an implementation for every method in the `.h`. Notice how for each method, the first two parameters are of type `JNIEnv *` and `jobject` types respectively.

- `JNIEnv *` - a pointer to the current JNI environment
- `jobject` - the Java object which the C++ is linked to

These are all the requirements for us to handle C++ objects using the Java code. Let's take a look at implementing the `Java_com_movlad_pcl_MyNativeObjectWrapper_alloc()` and `Java_com_movlad_pcl_MyNativeObjectWrapper_dispose()` methods. Because some PCL structures use smart pointers (which Java has no hand on directly), the use of a smart pointer wrapper is necessary (see `sptr_wrapper.h`). As such:

- For simple PCL structures (such as Point2d):
```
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
```
void Java_com_movlad_pcl_Point2d_setX
(JNIEnv *env, jobject obj, jfloat x)
{
	get_handle<pcl::PointXY>(env, obj)->x = x;
}
```
- For PCL structures that use smart pointers:
```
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
```
void Java_com_movlad_pcl_PointCloud3d_clear(JNIEnv *env, jobject obj)
{
	pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloudPtr 
        	= sptr_wrapper<pcl::PointCloud<pcl::PointXYZRGB>>::get_sptr(env, obj);

	cloudPtr->clear();
}
```
For more information on the handle methods and the smart pointer wrapper check [Wrapping a C++ with JNI](https://thebreakfastpost.com/2012/01/23/wrapping-a-c-library-with-jni-part-1/) and [A C++ Smart Pointer wrapper for use with JNI](http://www.studiofuga.com/2017/03/10/a-c-smart-pointer-wrapper-for-use-with-jni/).
## Building and testing the project
With all the new sources created, use CMake to generate a `Makefile` (Unix-based operating systems) or a Visual Studio project (Windows). You can now compile the project according to your platform. Once you have your new native libraries (`.dll`, `.so`, `.dylib`), they must be placed appropriately within the `lib/natives` directory. For example, if you have compiled the source code for Windows 64bits, the `.dll` needs to be placed in `lib/natives/win32/x86_64/pcl-java`. When you are done updating the native shared libraries for all operating systems/architectures, you can push the new version artifacts to the `maven-releases` repository on your local Nexus server, as instructed [here](https://github.com/vmoglan/pcl-java/wiki/Using-Nexus-Repository-Manager-for-PCL-Java#after-project-extension).

After updating the artifacts, in the project's root folder:
```
cd pcl-java-all
mvn test
```

