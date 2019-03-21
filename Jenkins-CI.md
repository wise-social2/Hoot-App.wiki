## Setting up Jenkins CI:

1) Download Jenkins from official website (https://jenkins.io/)

2) Once downloaded, attempt to open Jenkins. 
   You will see an access error message 
   To resolve: 
             - Go to locked folder Jenkins/Home/secrets
             - Right click, get info
             - Click on bottom right padlock 
             - Enter password to unlock
             - Click on the '+' in the  bottom left corner 
             - Add yourself as a read and write user apply and save
             - Go to secrets folder > temporary password file copy the temporary password and put that into your 
               Jenkins browser to get access
             - install basic plugins
             

3) Configure Jenkins 
   Manage Jenkins > Configure System > Global Properties
   Tick environment variables
   Name ANDROID_HOME
   Value (Go to Android Studios > Tools > SDK Manager and copy Android SDK Location pathway)
