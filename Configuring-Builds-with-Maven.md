# Configuring Builds with Maven <!-- omit in toc -->

- [Plugins](#plugins)
- [Tool Configuration](#tool-configuration)
  - [Maven](#maven)
  - [Java](#java)
- [New Project](#new-project)
- [Code Changes](#code-changes)
- [Manually Testing (locally)](#manually-testing-locally)
- [Testing Jenkins](#testing-jenkins)
  - [Results?](#results)
- [Sanity Check](#sanity-check)
- [Next Steps](#next-steps)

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

Now that we've made changes, let's commit and push to see what happens: 

```
$ git commit -m "Testing changes for Maven integration"
[master 1c518f5] Testing changes for Maven integration
 2 files changed, 21 insertions(+), 2 deletions(-)
 rename src/main/java/{ => com/tvanover/learn}/JenkinsBuild.java (81%)
```

```
$ git push origin master
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (10/10), 1.08 KiB | 183.00 KiB/s, done.
Total 10 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/tylervanover/jenkins-tutorial.git
   83e6c98..1c518f5  master -> master
```

### Results?

When we check the delivery of our webhook, we can see a success on the PUSH event: 

<img src="img/maven/maven-webhook-success.png">

And we can see a good POST from `ngrok`: 

<img src="img/maven/ngrok-maven-delivery-success.png">

Our Jenkins box shows a build success: 

<img src="img/maven/jenkins-build-success.png">

So let's validate build #1. The workspace for our project shows a `target/` folder, which bodes well. 

<img src="img/maven/target-folders-built.png">

Let's dig in a bit further, and check the workspace files themselves. 

<img src="img/maven/jar-file-generated.png">

We can see our generated build files listed here, including our `jenkins-tutorial-1.0-SNAPSHOT.jar`. 

Finally, let's grab the JAR from the files and see if we can run it. I'll just run it from my downloads folder for now:

<img src="img/maven/jenkins-jar-download.png">

Now, if we run the jar: 

```
$ pwd
/d/downloads/

$ java -jar jenkins-tutorial-1.0-SNAPSHOT.jar
Hello, world!
```

**Great!** Our Jenkins process allows us to now receive hooks from GitHub on a PUSH event, triggering Maven builds for our project. 

## Sanity Check

Now that we have build steps in place, let's verify by breaking our build once again. We'll modify the source code slightly to ensure the maven build isn't successful:

```java
package com.tvanover.learn;

public class JenkinsBuild {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
        System.Break.This.Won'tCompile'; // This is going to break
    }
}
```

Next we'll stage the changes and commit: 

```
$ git add .

$ git commit -m "This is going to break our maven build"
[master 48775c8] This is going to break our maven build
 1 file changed, 1 insertion(+)
```

And then we'll push: 

```
$ git push origin master
Enumerating objects: 17, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (9/9), 626 bytes | 125.00 KiB/s, done.
Total 9 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/tylervanover/jenkins-tutorial.git
   1c518f5..48775c8  master -> master
```

Let's verify that our webhook delivered correctly: 

<img src="img/maven/maven-webhook-success-for-bad-build.png">

And we have a hit on `ngrok`: 

<img src="img/maven/ngrok-maven-delivery-success-bad-build.png">

Finally, we should look at the Jenkins dashboard. 

<img src="img/maven/jenkins-build-failure.png">

**Success**! Er, I mean, **Failure**! We have a failed build, just as we would expect. If we inspect the build log we can see what was the root cause. 

```
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ jenkins-tutorial ---
[INFO] Changes detected - recompiling the module!
[WARNING] File encoding has not been set, using platform encoding UTF-8, i.e. build is platform dependent!
[INFO] Compiling 1 source file to /var/jenkins_home/workspace/jenkins-tutorial-demo-mvn/target/classes
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] /var/jenkins_home/workspace/jenkins-tutorial-demo-mvn/src/main/java/com/tvanover/learn/JenkinsBuild.java:[6,30] unclosed character literal
[ERROR] /var/jenkins_home/workspace/jenkins-tutorial-demo-mvn/src/main/java/com/tvanover/learn/JenkinsBuild.java:[6,26] not a statement
[ERROR] /var/jenkins_home/workspace/jenkins-tutorial-demo-mvn/src/main/java/com/tvanover/learn/JenkinsBuild.java:[6,39] unclosed character literal
[ERROR] /var/jenkins_home/workspace/jenkins-tutorial-demo-mvn/src/main/java/com/tvanover/learn/JenkinsBuild.java:[6,32] not a statement
[INFO] 4 errors 
[INFO] -------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  6.626 s
[INFO] Finished at: 2019-08-22T01:22:06Z
[INFO] ------------------------------------------------------------------------
```

We should correct our build and then push back to GitHub afterward. 

## Next Steps

Things are coming together for the CI/CD future of our projects. However, there is another question we need to answer as builds progress. 

How do we manage all of these builds? Over time and as the breadth of our projects grow, we'll have more difficulty tracking the various artifacts, workspaces, outputs, etc. It may become a bit of a headache, especially as we move into various stages of release, betas, and so froth. 

The next step for us is to investigate a repository manager, such as [Nexus Repository Manager](https://www.sonatype.com/nexus-repository-sonatype). Essentially, we'll build the code in Jenkins and then deploy our targets to a repo for longer term storage (instead of cluttering up the Jenkins workspaces). 


