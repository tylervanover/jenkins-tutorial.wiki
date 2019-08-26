# Configuring Nexus Repo Manager for Deploying Builds <!-- omit in toc -->

- [Nexus Repository OSS](#nexus-repository-oss)
- [Installation](#installation)
- [Deploy User](#deploy-user)
- [Blob Stores](#blob-stores)
- [Repositories](#repositories)
- [Maven POM](#maven-pom)
- [Maven Global Settings](#maven-global-settings)
- [Jenkins Project Settings](#jenkins-project-settings)
- [Closing the loop](#closing-the-loop)
- [Webhook](#webhook)
- [Jenkins Successes](#jenkins-successes)
- [Nexus](#nexus)

In the last guide, all about configuring our Jenkins box to [manage the Maven builds](Configuring-Builds-with-Maven.md), we tested the initial CI/CD loop that underpins our development cycle. Once the webhooks from GitHub were processed by Jenkins, and the Maven plugin built our project, we were done. 

Now, we'll go one step further by having our builds be sent to their final destinations -- a repository manager.

## Nexus Repository OSS

The repository manager of choice for my current CI/CD loop is [Nexus Repository OSS](https://www.sonatype.com/nexus-repository-oss). It is a widely known/used repository manager, and the free version more than suits my needs. 

I've decided to install Nexus locally on Windows as a service. I've found direct Windows integration pretty straightforward with the Nexus .exe, while the Docker image I've had some problems with:
* Slow load times
* Blob stores

## Installation

To install, simply open a cmd shell in the directory containing the Nexus.exe. Then: 

```
nexus /install "Nexus Repository Manager"
```

This creates a service in Windows that automatically starts with my device: 

<img src="img/nexus/nexus-service.png" width=50%>

The UI can be accessed from [http://localhost:8081](127.0.0.1:8081)

<img src="img/nexus/nexus-home.png">

## Deploy User

We'll want to create a non-admin user that can be used for deploying artifacts from our Jenkins box. 

I've created a simple `jenkins-manager` user and tailored their permissions to just the repositories I care about deploying to: 

<img src="img/nexus/deploy-user.png" width=50%>

> Note: The role `deploy-manager` is a custom role

## Blob Stores

Next, we need to find a home for our deployed artifacts. Because I am running Nexus locally as a Windows service, I will be pointing the blob store to a local path. 

<img src="img/nexus/admin-configure-blob.png">

The blob path is pointing to a local drive: 

<img src="img/nexus/blob-paths.png" width=40%>

## Repositories

For the time being, we'll primarily focus on the `maven-snapshots` repository. First, it's type is **hosted**, meaning it is local to my instance of Nexus. We're not quite ready to post out to the greater internet, so for now we should keep it local. 

Secondly, `maven-snapshots` is the repository to use for `SNAPSHOT` builds, or, builds that are not quite ready for release. Since we're in the midst of development, we will use this. 

<img src="img/nexus/maven-snapshots.png" width=50%>

Clicking on this will bring us to the settings page for the repository: 

<img src="img/nexus/maven-repos.png" width=50%>

One item we should make note of is the URL: `http://localhost:8081/repository/maven-snapshots/`. We'll use this later in our Maven project settings in Jenkins. 

## Maven POM

We need to update our project POM in order for Maven to know where to send our artifacts. 

Since we're using Nexus now (and for the foreseeable future), we'll opt to skip Maven's default deployment plugin and use the Nexus plugin. 

Let's add the following to our POM in the `<plugins>` section: 

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-deploy-plugin</artifactId>
    <version>2.8.2</version>
    <configuration>
        <skip>true</skip>
    </configuration>
</plugin>
<plugin>
    <groupId>org.sonatype.plugins</groupId>
    <artifactId>nexus-staging-maven-plugin</artifactId>
    <version>1.6.8</version>
    <executions>
        <execution>
            <id>default-deploy</id>
            <phase>deploy</phase>
            <goals>
                <goal>deploy</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <serverId>nexus</serverId>
        <nexusUrl>http://localhost:8081/</nexusUrl>
        <skipStaging>true</skipStaging>
    </configuration>
</plugin>
```

Essentially, we're going to SKIP the current maven deploy plugin and use the artifact `nexus-staging-maven-plugin` from `org.sonatype.plugins`. 

We're telling the plugin that our nexus server can be found at `http://localhost:8081`. 

Next, we need to add section under our POM, past the `<build>` section: 

```xml
<distributionManagement>
    <repository>
        <id>maven-releases</id>
        <name>maven-releases</name>
        <url>http://localhost:8081/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>maven-snapshots</id>
        <url>http://localhost:8081/repository/maven-snapshots/</url>
    </snapshotRepository>

</distributionManagement>
```

Now, Maven knows that for distribution management (e.g, how to find repositories for pulling/deploying artifacts) we have two new entries: 
* `maven-releases` for the primary repository
* `maven-snapshots` for the snapshot repository

Both have been configured with our local Nexus service URLs. 

## Maven Global Settings

Deploying to Nexus is considered a secured operation; therefore, we will need to configure some form of authentication to put our artifacts out there. 

In the Maven `settings.xml` file, we need to add the following server entry: 

```xml
  <servers>
    <!-- add a new entry here -->
	<server>
		<id>maven-snapshots</id>
		<username>jenkins-manager</username>
		<password>{jenkins manager password}</password>
	</server>
```

We're identifying the `maven-snapshots` repository by ID, specifying the user of `jenkins-manager` (which we just previously built in Nexus), and then have provided the password for this user. 

## Jenkins Project Settings

One of our last steps will be to configure Jenkins to handle deploying the artifacts based on our POM. 

We need to add a **Post-Build Step** in the **Post Steps** section: 

<img src="img/nexus/post-steps.png" width=75%>

Now, after a successful build we'll have Jenkins run a `mvn deploy`. This step will use `pom.xml` as the default POM file if none is specified, so we'll leave the advanced section default. 

## Closing the loop

Okay, so now that we've configured the deployment steps, let's give it a test run! 

We'll make a moderate change to our project, then commit and push. This should trigger a webhook out to Jenkins, which will attempt to build our project. If the project is successful, then it will try to deploy the artifact to Nexus. 

Making a small change: 

```java
package com.tvanover.learn;

public class JenkinsBuild {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
        System.out.println("Fixed the build!"); // Now it is fixed
        System.out.println("A small change to test Nexus"); // ** This is our new change **
    }
}
```

Commit and push: 

```
$ git commit -m "Testing the Nexus loop is closed!"
[master 0546e7c] Testing the Nexus loop is closed!
 1 file changed, 1 insertion(+), 1 deletion(-)

yetijones@KLONGO_SMASH MINGW64 /d/repos/jenkins-tutorial (master)
$ git push origin master
Enumerating objects: 17, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (9/9), 628 bytes | 157.00 KiB/s, done.
Total 9 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/tylervanover/jenkins-tutorial.git
   966ccf0..0546e7c  master -> master
```

## Webhook

The webhook was sent successfully: 

<img src="img/nexus/webhook-success.png" width=75%>

## Jenkins Successes

Our project was built without any errors: 

<img src="img/nexus/jenkins-build-success.png" width=50%>

To verify, we'll check the build changes and sanity check that it is our latest commit: 

<img src="img/nexus/build-changes.png" width=75%>

Finally, we can look in the console output of our build to see some noteworthy steps:

```
[INFO] --- maven-deploy-plugin:2.8.2:deploy (default-deploy) @ jenkins-tutorial ---
[INFO] Skipping artifact deployment
[INFO] 
[INFO] --- nexus-staging-maven-plugin:1.6.8:deploy (default-deploy) @ jenkins-tutorial ---
[INFO] Performing deferred deploys (gathering into "D:\jenkins\workspace\jenkins-tutorial-demo-mvn\target\nexus-staging\deferred")...
[INFO] Installing D:\jenkins\workspace\jenkins-tutorial-demo-mvn\target\jenkins-tutorial-1.0-SNAPSHOT.jar to {path}\jenkins-tutorial\1.0-SNAPSHOT\jenkins-tutorial-1.0-SNAPSHOT.jar
[INFO] Installing D:\jenkins\workspace\jenkins-tutorial-demo-mvn\pom.xml to {path}\jenkins-tutorial-1.0-SNAPSHOT.pom
[INFO] Deploying remotely...
[INFO] Bulk deploying locally gathered artifacts from directory: 
[INFO]  * Bulk deploying locally gathered snapshot artifacts
Downloading from maven-snapshots: http://localhost:8081/repository/maven-snapshots/com/tvanover/learn/jenkins-tutorial/1.0-SNAPSHOT/maven-metadata.xml
Uploading to maven-snapshots: http://localhost:8081/repository/maven-snapshots/com/tvanover/learn/jenkins-tutorial/1.0-SNAPSHOT/jenkins-tutorial-1.0-20190826.023243-1.jar
Progress (1): 2.0/2.9 kB
Progress (1): 2.9 kB    
...
Uploaded to maven-snapshots: http://localhost:8081/repository/maven-snapshots/com/tvanover/learn/jenkins-tutorial/1.0-SNAPSHOT/jenkins-tutorial-1.0-20190826.023243-1.jar (2.9 kB at 18 kB/s)
...
Uploaded to maven-snapshots: http://localhost:8081/repository/maven-snapshots/com/tvanover/learn/jenkins-tutorial/maven-metadata.xml (292 B at 2.9 kB/s)
[INFO]  * Bulk deploy of locally gathered snapshot artifacts finished.
[INFO] Remote deploy finished with success.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  4.480 s
[INFO] Finished at: 2019-08-25T21:32:43-05:00
[INFO] ------------------------------------------------------------------------
Finished: SUCCESS
```

We can see where the default deployment step was skipped. Then we can see where our JAR and POM were installed locally. Next, we see the text **Deploying remotely...**, followed by upload progress to the local Nexus server. Finally, there is a notification that the remote deployment completed with success. 

## Nexus

Now, if we look in Nexus in the `maven-snapshots` repository we can see that our artifact was indeed deployed! 

<img src="img/nexus/deployed-successfully.png" width=75%>

Our project structure `com\tvanover\learn\jenkins-tutorial\` was created, and our `1.0-SNAPSHOT` was deployed along with some metadata files. 

If we look on the right we'll see a bunch of information about the deployed artifact. And further down on the right we'll see a POM `dependency` entry that looks like: 

```xml
<!-- Insert this snippet into your pom.xml -->

<dependency>
  <groupId>com.tvanover.learn</groupId>
  <artifactId>jenkins-tutorial</artifactId>
  <version>1.0-20190826.023243-1</version>
</dependency>
```

So what does it all mean? Now, if we want to pull in our `jenkins-tutorial` project to another Maven project, we can grab what was deployed at this snapshot and version. All we have to do is tell our next Maven project to look at the same Nexus URL. 

