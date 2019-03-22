## Setting up Jenkins CI:

1.  Download Jenkins from official website (https://jenkins.io/)

2.  Once downloaded, attempt to open Jenkins. This will open a browser with an access error message. To resolve: 

```
*   Go to locked folder Jenkins/Home/secrets
*   Right click, get info
*   Click on bottom right padlock 
*   Enter password to unlock
*   Click on the '+' in the  bottom left corner 
*   Add yourself as a read and write user apply and save
*   Go to secrets folder > temporary password file copy the temporary password and put that into your 
    Jenkins browser to get access
*   Install basic plugins
```

             

4. Configure Jenkins 
*    Go to Manage Jenkins > Configure System > Global Properties
*    Tick environment variables
*    In the 'Name' Field type ANDROID_HOME
*    In the 'Value' Field type your SDK pathway (Go to Android Studios > Tools > SDK Manager and copy Android SDK 
     Location pathway)

Follow the rest of the steps at this link:
https://medium.com/nonstopio/set-up-jen[https://medium.com/nonstopio/set-up-jenkins-for-android-continuous-integration-9ffcc70315da](https://medium.com/nonstopio/set-up-jenkins-for-android-continuous-integration-9ffcc70315da)kins-for-android-continuous-integration-9ffcc70315da

### If builds are failing due to this error:

```
Error: Could not find or load main class org.gradle.wrapper.GradleWrapperMain
Caused by: java.lang.ClassNotFoundException: org.gradle.wrapper.GradleWrapperMain
Build step 'Invoke Gradle script' changed build result to FAILURE
Build step 'Invoke Gradle script' marked build as failure
Archiving artifacts
```

run:

```
brew install gradle
```
```
gradle wrapper
```

## Dockerize
https://hub.docker.com/r/jenkins/jenkins

## Push to cloud
https://docs.docker.com/machine/examples/aws/
