# Point-Cloud Library for Java - Artifacts and Native Dependencies

## Introduction
The `pcl-java` project depends on native shared libraries to work. These libraries are bundled within a `.jar` file, which is ultimately uploaded as a Maven artifact to a repository (if you do not have one, set up a local one using [Nexus OSS](https://www.sonatype.com/nexus-repository-oss)). With each new version of `pcl-java`, new natives are generated and, as such, a new version of the Maven artifact containing natives needs to be published. This guide seeks to provide you with the necessary information of managing this process in case you want to fork the project. 

## Setup

### Adding servers
Once you have a repository that you can upload artifacts to, Maven needs to be configured with the server information of your repository. The `${user.home}/.m2/settings.xml` file must follow the structure below:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                          https://maven.apache.org/xsd/settings-1.0.0.xsd">
   <!-- ... -->

    <servers>
        <server>
            <id>maven-releases</id>
            <username><!-- your username --></username>
            <password><!-- your password --></password>
        </server>

        <server>
            <id>maven-snapshots</id>
            <username><!-- your username --></username>
            <password><!-- your password --></password>
        </server>
    </servers>
</settings>
```

### Updating `pom.xml`
Since a custom repository is used for `pcl-java`, you need to update the project's `pom.xml` file. For retrieving native dependencies from the custom repository, the repositories tag needs to contain the custom repository's information, instead of the default `gitlab-maven` information:

```xml
<repositories>
    <repository>
        <id><!-- e.g. maven-releases --></id>
        <url><!-- e.g. http://your-host:8081/repository/maven-releases/ -->/maven</url>
    </repository>
</repositories>
```
To upload the artifact of the `pcl-java` parent project to the custom repository, the distribution management tag must be changed to:

```xml
<distributionManagement>
    <repository>
        <id><!-- e.g. maven-releases --></id>
        <url><!-- e.g. http://your-host:8081/repository/maven-releases/ --></url>
    </repository>
    <snapshotRepository>
        <id><!-- e.g. maven-snapshots --></id>
        <url><!-- e.g. http://your-host:8081/repository/maven-snapshots/ --></url>
    </snapshotRepository>
</distributionManagement>
```

### Uploading natives artifact
After compiling the `pcl-java` native shared libraries for each platform (see [Developer's Guide](https://github.com/vmoglan/pcl-java/wiki/Developer's-Guide)), place them within a `natives` directory in the root directory of the project, preserving the structure presented below:
```bash
natives
├── linux
│   └── x86_64
│       └── libpcl_java.so
└── win32
    └── x86_64
        └── pcl_java.dll
```
To bundle the directory as a `.jar` (without the `natives` root) and upload it to your repository as a maven artifact:
```bash
jar cMf pcl-java-natives.jar -C natives .
mvn deploy:deploy-file -DgroupId=com.movlad.pcl-java -DartifactId=natives -Dclassifier=natives-all -Dversion=`# your version of pcl-java` -DgeneratePom=true -Dpackaging=jar -DrepositoryId=`#e.g. maven-releases` -Durl=`# e.g. http://your-host:8081/repository/maven-releases/` -Dfile=pcl-java-natives.jar
```

## Tests and deployment
If you have followed the above instructions properly, you should now be able to test and deploy the project with the following commands:
```bash
mvn clean test
mvn deploy
```