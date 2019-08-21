# Configuring Builds with Maven

In the last guide, all about [configuring the GitHub connection](Configuring-the-GitHub-Connection), I had a dummy project in place to help me validate that webhooks and PUSH events were being properly received by our Jenkins box. 

This dummy project was configured as a Maven project, but in fact I never defined any build steps or other life cycle steps for the project to take. 

Effectively, any "build" would produce nothing, and always return a success. 

> Note: This is an effective albeit impractical approach to prevent bad builds

Now, I'll configure my Maven project to run through build events, configure the Jenkins job to execute the build, and verify that we have the project appropriate output. 

## Plugins

We need to make sure that the Maven plugin for Jenkins is installed on the Jenkins box. 

Navigate to **Manage Jenkins** and then **Manage Plugins**:

<img src="img/maven/manage-plugins.png">

Then check that we currently have **Maven Integration Plugin** installed: 

<img src="img/maven/maven-integration-plugin.png">

It's currently installed, and we're using version [3.4](https://wiki.jenkins.io/display/JENKINS/Maven+Project+Plugin) (latest since July 31st, 2019).

## Tool Configuration

Next, we should configure the tools for Maven and Java: 

<img src="img/maven/global-tool-config.png">

### Maven
Scroll to the bottom of the page and have Jenkins add a Maven installation: 

<img src="img/maven/maven-installation-details.png">

### Java

We already have a JDK installed via the Docker image for Jenkins. So instead of having Jenkins install it automatically, we'll redirect to the existing `$JAVA_HOME`. 

The existing `$JAVA_HOME` is: 

```
root@38b1bff86ce8:/# echo $JAVA_HOME
/usr/local/openjdk-8
```

We should verify the version suits our needs:

```
root@38b1bff86ce8:/# java -version
openjdk version "1.8.0_222"
OpenJDK Runtime Environment (build 1.8.0_222-b10)
OpenJDK 64-Bit Server VM (build 25.222-b10, mixed mode)
root@38b1bff86ce8:/#
```

OpenJDK 8 will be just fine for us. 

Then we just need to configure this in Jenkins: 

<img src="img/maven/jdk-install-details.png">

## New Project

We'll build out a new Maven Project to utilize the updated setup. First we should create a new item: 

<img src="img/maven/new-maven-project.png">

When configuring the project we are going to keep most settings the same for the General info, GitHub details, and Source Code Management. We're also going to receive GitHub hooks for GITScm Polling as before. 

In the Build section, I want to use the phases `clean package` for each build. 

<img src="img/maven/jenkins-build-configuration.png">

## Code Changes

First, we should update our **pom.xml** to include an appropriate build so that we avoid the `No main manifest attribute found in {jar}` error. To do this, we'll use the `maven-jar-plugin`:

```xml
<build>
    <plugins>
        <plugin>
            <!-- Build an executable JAR -->
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jar-plugin</artifactId>
            <version>3.0.0</version>
            <configuration>
                <archive>
                    <manifest>
                        <mainClass>com.tvanover.learn.JenkinsBuild</mainClass>
                    </manifest>
                </archive>
            </configuration>
        </plugin>
    </plugins>
</build>
```

I've also slightly updated my source code with an appropriate package: 

```java
package com.tvanover.learn;

public class JenkinsBuild {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```

## Manually Testing (locally)

Just to make sure our code should compile to a runnable jar, let's run the `mvn clean package` in the local workstation:

```
$ mvn clean package
[INFO] Scanning for projects...
[INFO]
[INFO] ----------------< com.tvanover.learn:jenkins-tutorial >-----------------
[INFO] Building jenkins-tutorial 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO]
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ jenkins-tutorial ---
 ...
[INFO]
[INFO] --- maven-jar-plugin:3.0.0:jar (default-jar) @ jenkins-tutorial ---
[INFO] Building jar: D:\repos\jenkins-tutorial\target\jenkins-tutorial-1.0-SNAPSHOT.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.809 s
[INFO] Finished at: 2019-08-21T00:22:14-05:00
[INFO] ------------------------------------------------------------------------
```

Then we can validate the JAR runs correctly: 

```
$ java -jar target/jenkins-tutorial-1.0-SNAPSHOT.jar
Hello, world!
```

**Great!** We have a working POM and a runnable JAR afterward. 

## Testing Jenkins


