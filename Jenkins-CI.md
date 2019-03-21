## Setting up Jenkins CI:

1.  Download Jenkins from official website (https://jenkins.io/)

2.  Once downloaded, attempt to open Jenkins. 
3.  You will see an access error message 
```
   To resolve: 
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
             

3. Configure Jenkins 
*    Go to Manage Jenkins > Configure System > Global Properties
*    Tick environment variables
*    In the Name Field type ANDROID_HOME
*    In the Value Field type your SDK pathway (Go to Android Studios > Tools > SDK Manager and copy Android SDK 
     Location pathway)
