# Requirements
- Java Development Kit 8
- Maven
- Nexus Repository Manager
- Python 3.X

# Setup
Using `pcl-java` as a dependency in your Maven project requires that you set up a local Nexus Repository Manager for now, as instructed [here](https://github.com/vmoglan/pcl-java/wiki/Using-Nexus-Repository-Manager-for-PCL-Java#after-project-extension). Then:
1. Add the local repository to your `pom.xml` file:
```
<!-- project repositories -->
<repositories>
	<repository>
		<id>maven-releases</id>
		<name>maven-releases</name>
		<url>http://localhost:8081/repository/maven-releases/</url>
	</repository>
</repositories>
```
2. Configure the `nativedependencies-maven-plugin` to unpack the native dependency `.jar` files:
```
<!-- unpacking natives in the target folder -->
<plugin>
	<groupId>com.teamtter.mavennatives</groupId>
	<artifactId>nativedependencies-maven-plugin</artifactId>
	<version>1.0.6</version>
	<executions>
		<execution>
			<id>unpacknatives</id>
			<phase>generate-resources</phase>
			<goals>
				<goal>copy</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```
3. Configure the `exec-maven-plugin` to set the `java.library.path` to the directory containing the unpacked native dependencies (_i.e._ `target/natives`):
```
<plugin>
	<groupId>org.codehaus.mojo</groupId>
	<artifactId>exec-maven-plugin</artifactId>
	<version>1.6.0</version>

	<configuration>
		<executable>java</executable>
		<arguments>
		        <!-- the next line sets java library path to where the natives are unpacked -->
			<argument>-Djava.library.path=${project.build.directory}/natives</argument>
			<argument>-classpath</argument>
			<classpath />
			<argument>com.movlad.pcl.examples.SphereDetection</argument>
		</arguments>
	</configuration>
</plugin>
```
4. For tests, configure the `maven-surefire-plugin` to set the `java.library.path` to the directory containing the unpacked native dependencies (_i.e._ `target/natives`).
```
<!-- maven surefire for tests -->
<plugin>
   <groupId>org.apache.maven.plugins</groupId>
     <artifactId>maven-surefire-plugin</artifactId>
     <version>2.22.0</version>
     <configuration>
       <forkMode>once</forkMode>
       <argLine>-Djava.library.path=target/natives</argLine>
     </configuration>
</plugin>
```
That's it. Tests can be run with `mvn test`. To run your Java application, use `mvn exec:exec`.