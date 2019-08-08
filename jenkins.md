You can also use our jenkinsfile to deploy the website. 
Your jenkins will need to have access to a docker socket (to build the static images).
You need to manually add a upload stage.

How it works for us is the following

```groovy
docker {
       image 'jojomi/hugo:latest'
       args '-v tos_work:/output'
}
```

tos_work is our docker volume that serves the static html.
You probably want to mount it to some volume and then use that docker volume in the next stage to push it to your own static webpage server.

The build usually takes 1 to 2 seconds to build for us