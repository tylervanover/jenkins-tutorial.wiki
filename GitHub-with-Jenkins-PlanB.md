# GitHub with Jenkins Plan B

While working through the issue of "No Valid Crumb", I'll just use a post commit hook for the time being and then otherwise trigger my builds manually: 

```
$ cat post-commit
#!/bin/sh
curl -u jenkins:{API_TOKEN} -X POST https://{secret}.ngrok.io/job/jenkins-tutorial-demo-planb/build?delay=0sec
```

> Note: the Windows and Git Bash setup requires a `#!/bin/sh` to work correctly

To test the hook, I've made some minor changes to my source code with a simple "Hello world!": 

```
public class JenkinsBuild {
    public static void main(String[] args) {
        System.out.println("Hello world, it's a test!");
    }
}
```

And have staged them for commit: 

```
git add .
```

Then committed it: 

And now, I see in my build dashboard: 

<img src="img/git/it-works.png">

