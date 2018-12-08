This guide seeks to provide all the necessary information necessary to compile and extend the `pcl-java` library.
# Requirements
- Java Development Kit 8
- Maven
- Nexus Repository Manager
- Point-Cloud Library and dependencies
- CMake
# Setup
## Installing Point-Cloud Library and dependencies
The project is based on [version 1.8.1 of the Point-Cloud Library](https://github.com/PointCloudLibrary/pcl/releases/tag/pcl-1.8.1).
### Windows
The organisation behind PCL provide Windows binaries that can be found on the link above. One problem that you may run into when installing the version for Windows is that the path for OpenNI may be too long to be automatically added by the installation wizard; in this case you have to manually add it.
### Ubuntu
You need to compile the library from source on Ubuntu. First, install the following dependencies:
- Eigen 3
- Flann 1.9.1
- Boost
- VTK 8.0.1
- OpenNI and OpenNI2

Once these libraries are installed, download the source code that can be found on the link above and follow the instructions [here](http://pointclouds.org/documentation/tutorials/compiling_pcl_posix.php) to compile the PCL library using CMake.
