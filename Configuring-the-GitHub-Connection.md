# Configuring the GitHub Connection with GitHubHook SCM Polling  <!-- omit in toc -->

- [Global configuration](#global-configuration)
- [Per project settings](#per-project-settings)
- [Setting up a reverse proxy](#setting-up-a-reverse-proxy)
  - [Starting the tunnel](#starting-the-tunnel)
  - [Adding the webhook](#adding-the-webhook)
- [Testing the setup](#testing-the-setup)
  - [Deploy Key](#deploy-key)
  - [Direct Commit](#direct-commit)
- [Test Again](#test-again)
- [Testing with a commit and a push to GitHub](#testing-with-a-commit-and-a-push-to-github)
- [Review the builds](#review-the-builds)
- [Check GitHub again](#check-github-again)
- [Breaking our build](#breaking-our-build)

We'll let Jenkins hook into our git repositories on GitHub as one potential code source. 

## Global configuration

First, we need to setup the global Git settings. 

We should navigate to **Manage Jenkins** and then **Configure System**: 

<img src="img/mail/manage-system.png">

Next, we need to scroll down until we find the **Git Plugin** section. We should fill out the values it requests for `user.name` and `user.value` according to our git setup: 

<img src="img/git/plugin-settings.png">

We should then save and apply. 

## Per project settings

The **Git Plugin** can be configured per project. Let's test this out now with a simple demo job: 

> NOTE: This job won't actually perform any build steps, rather we'll be validating the connection to GitHub and establishing a process with SCM Polling

First, we should create a new item: 

<img src="img/git/new-item.png">

We'll simply name it `jenkins-tutorial-demo-planb`, and choose **Freestyle project**: 

<img src="img/git/new-project-screen.png">

> I'll leave what happened to Plan A up to the reader's imagination

We'll configure the Git project settings to match the [jenkins-tutorial](https://github.com/tylervanover/jenkins-tutorial) accompanying this wiki. 

<img src="img/git/project-config-1.png">

Then we'll move onto the Source Code Management (SCM) section: 

<img src="img/git/project-config-2.png">

Finally, we'll establish a GitHub hook trigger so that Jenkins will receive a PUSH hook from the repo: 

<img src="img/git/project-config-3.png">

## Setting up a reverse proxy

Since I'm not hosting my own webserver and am running Jenkins locally, I need a way to expose the local webserver so I can deliver webhooks to a "real" payload URL. 

I'll use [ngrok](https://dashboard.ngrok.com/get-started) to do this. It has a free tier, which works well for my needs. I found documentation to explain the setup process and integration with Jenkins [here](https://medium.com/@developerwakeling/setting-up-github-webhooks-jenkins-and-ngrok-for-local-development-f4b2c1ab5b6). 

Once I've unpacked the .exe and have added it to my path, I just need to connect my account to the local program: 

```
$ ngrok authtoken {your-secret-token}
Authtoken saved to configuration file: {home}/.ngrok2/ngrok.yml
```

You should only need to do this once.

### Starting the tunnel

Now I just need to fire up a tunnel from ngrok to port 8080: 

```
ngrok http 8080
```

Once the service starts it should show a list of URLs to use for forwarding: 

```
ngrok by @inconshreveable                                                                                                                (Ctrl+C to quit)

Session Status                online
Account                       Your Name (Plan: Free)
Version                       2.3.34
Region                        United States (us)
Web Interface                 http://127.0.0.1:4040
Forwarding                    http://{secret}.ngrok.io -> http://localhost:8080
Forwarding                    https://{secret}.ngrok.io -> http://localhost:8080
```

The URL to use is http(s)://{secret}.ngrok.io as the root of our Jenkins service. 

> Note: On a free plan, this URL changes every time you start back up the tunnel. If this is too much of a headache, you can pay $5 to reserve a custom name. 

Anytime we want to monitor activity we can open up [http://localhost:4040](http://127.0.0.1:4040) to view the dashboard:

<img src="img/git/ngrok-dashboard.png">

### Adding the webhook 

Then we'll add a webhook on the GitHub repository: 

<img src="img/git/add-webhook.png">

Finally, we need to setup a Deploy Key for our jenkins box. 

## Testing the setup

We should make sure everything is speaking to each other. 

### Deploy Key
First, I'll make sure my jenkins box can authenticate with GitHub: 

```
jenkins@38b1bff86ce8:/$ ssh git@github.com
The authenticity of host 'github.com (MY.IP.ADDR.ESS)' can't be established.
RSA key fingerprint is {KEY}
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,MY.IP.ADDR.ESS' (RSA) to the list of known hosts.
PTY allocation request failed on channel 0
Hi tylervanover/jenkins-tutorial! You've successfully authenticated, but GitHub does not provide shell access.
Connection to github.com closed.
jenkins@38b1bff86ce8:/$
```

**Great!** We have successfully authenticated with a Deploy Key to the project. 

### Direct Commit
Next, I'll try sending a PUSH just by making a commit directly on GitHub. Let me edit the README: 

<img src="img/git/test-commit-webhook.png">

This resulted in a 403 rejected due to: 

```
<html>
<head>
<meta http-equiv="Content-Type" content="text/html;charset=utf-8"/>
<title>Error 403 No valid crumb was included in the request</title>
</head>
<body><h2>HTTP ERROR 403</h2>
<p>Problem accessing /. Reason:
<pre>    No valid crumb was included in the request</pre></p><hr><a href="http://eclipse.org/jetty">Powered by Jetty:// 9.4.z-SNAPSHOT</a><hr/>

</body>
</html>
```

I had a bunch of issues getting my webhook payload to deliver correctly, always resulting in a 403.

It turns out that I need to provide an API access token to Jenkins and also configure this in my webhook during setup. 

Also, the trailing `/` is important in the payload url: 

```
https://{secret}.ngrok.io/github-webhook/

instead of 

https://{secret}.ngrok.io/github-webhook
```

## Test Again

After applying my lessons learned, this gives me a success when testing the webhook:

<img src="img/git/successful-delivery.png">

And if I review the reverse proxy manager, I see I have a success as well:

<img src="img/git/ngrok-monitor-200-get-ok.png">

## Testing with a commit and a push to GitHub

So now let's try to validate everything's working by commit and pushing to GitHub. 

I've created a very basic Java program under src/main/java/JenkinsBuild.java in IntelliJ: 

```java
public class JenkinsBuild {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```

Now I'll stage the changes for commit: 

```
$ git add .
```

And finally commit then push: 

```
$ git commit -m "Testing out new webhook"
[master b288967] Testing out new webhook
 2 files changed, 73 insertions(+), 18 deletions(-)
 create mode 100644 src/main/java/JenkinsBuild.java
```

```
$ git push origin master
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (8/8), 1.33 KiB | 271.00 KiB/s, done.
Total 8 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To https://github.com/tylervanover/jenkins-tutorial.git
   90fdf9a..b288967  master -> master
```

## Review the builds

In Jenkins we can see our build was successful: 

<img src="img/git/build-success.png">

> Note: I had a few other....less successful attempts (#1 -- #3). Let's just pretend those don't exist for now. 

If we examine the polling log, we'll find a poll for the SCM based on the webhook: 

```
Started on Aug 20, 2019 4:12:17 AM
Started by event from {MY.IP.ADDR.ESS} ⇒ https://{secret}.ngrok.io:8080/github-webhook/ on Tue Aug 20 04:12:17 UTC 2019
No existing build. Scheduling a new one.
Done. Took 11 ms
Changes found
```

## Check GitHub again

If we go look at the deliveries from our webhook, we'll once again see a success!

<img src="img/git/successful-delivery-push-event.png">

## Breaking our build

To validate that Jenkins is actually "building" our source, we should make sure it's tracking changes:

So let's "break" our project: 

```java
    public class JenkinsBuild {
        public static void main(String[] args) {
            System.out.println("Hello, world!");
x               > This should break the code #
        }
    }
```

Then we'll stage and commit once more: 

```
$ git add .

$ git commit -m "Breaking the build"
[master 62f967a] Breaking the build
 2 files changed, 8 insertions(+), 13 deletions(-)
```

And finally push to the repository: 

```
$ git push origin master
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (8/8), 690 bytes | 172.00 KiB/s, done.
Total 8 (delta 4), reused 0 (delta 0)
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
To https://github.com/tylervanover/jenkins-tutorial.git
   b288967..62f967a  master -> master
```

In the builds history we see another success, but with our changes from the most recent commit: 

<img src="img/git/success-again.png">

The changes were picked up:

<img src="img/git/changes-picked-up.png">

The diff is shown: 

<img src="img/git/diff.png">

> NOTE: Since we actually didn't configure any build steps, **WE'RE NOT REALLY BUILDING THE PROJECT**. We'll cover this in another section. Now that we have connection to GitHub established and a means to receive HOOKS via SCM Polling, we can better prep for building projects

