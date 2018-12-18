# Setup
The project depends on Maven artifacts that contain the dynamic libraries for the native code; these libraries are to be unpacked within the `pcl-java-all/target/natives` directory which is added to the `java.library.path` upon building with Maven. These artifacts cannot currently be found anywhere online, so you need to set up a local repository yourself to be able to run tests. 

First, get the nexus repository manager [here](https://www.sonatype.com/nexus-repository-oss); you can find the documentation [here](https://help.sonatype.com/repomanager3). Then, you can set up whatever password you want for your repository admin account, by default the username is `admin` and the password is `admin123`. Once Nexus is up and running, modify your Maven `settings.xml` file `${user.home}/.m2/settings.xml` as follows:

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                          https://maven.apache.org/xsd/settings-1.0.0.xsd">
   [...]

   <servers>
      <server>
         <id>maven-releases</id>
         <username>admin</username>
         <password>admin123</password> # or any other password that you have set up
      </server>

      <server>
         <id>maven-snapshots</id>
         <username>admin</username>
         <password>admin123</password>
      </server>
   </servers>

   [...]
</settings>
```
# Artifacts deployment 
## Initial clone
If you have just cloned this project for the first time and you want to test it out, deploy all required artifacts; in the project's root directory:
```
cd deploy-scripts && py deploy_all.py
```
## After project extension
If you extended the `pcl-java` library (_i.e._ released a new version) and you have placed the new native library files in their respective directories (_e.g._ `lib/natives/win32/x86_64/pcl-java/pcl-java.dll`), then do the following in the project's root directory (order is important):
```
cd deploy-scripts
py deploy_pcl_java.py
py deploy_pcl_java_natives.py
py deploy_pcl_java_all.py
```
You do not need to redo the deployment for the PCL natives artifact if the new version of `pcl-java` unless this new version is based on a new version of the Point-Cloud Library.

**NOTE:** When asked for `pcl` and `pcl-java` versions during the script execution, these are the version of `pcl` that you are building the project upon and the current version of `pcl-java` that you are using respectively.
