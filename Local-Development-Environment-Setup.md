## Installing IntelliJ IDE
<img src="https://pbs.twimg.com/profile_images/803204448675856388/6eqoPNuy.jpg" width="128" align="right" />
JetBrains offers their complete development suite to students free of charge. Navigate to https://www.jetbrains.com/student/ and sign up with your UNB email. Once verified you will have access to the JetBrains suite. Download and install the IntelliJ Idea IDE.

## Setting up the Project
First, you want to create a new project with `Check out from version control` and select the GitHub option. Click `Create API Token` and login using your GitHub credentials. Hit next, select the `SWE-4103-Group-3` repository, select `Clone`.

Checkout the correct branch, if you're not already on it. The `develop` branch is probably what you want. You may be able to do so in IntelliJ itself, or you could do so from Git Bash. (see [this Stack Overflow article](https://stackoverflow.com/questions/1783405/how-do-i-check-out-a-remote-git-branch)).

You will probably need to add the JDK (Java Development Kit) as the project SDK if IntelliJ can't find it. There would be a yellow warning bar near the top of the editor. You have to manually find the file on your computer and point IntelliJ to the correct location. If you've never compiled/run Java code on this machine then you may have to download it. Google `Java SDK <Your OS> install` to install it, and after installing point IntelliJ to wherever you installed it to

Attempt to build the project by selecting `Build Project` from the top menu. If you do not have MySQL installed, follwow [this wiki](https://github.com/SWE-4103-Group-3/Project/wiki/Database-Setup-for-Windows). If you have MySQL installed and configured correctly, you can now attempt to run the project by opening `TrackerApplication.java` and right clicking inside the editor and selecting run. If this option does not appear (and likely won't on windows machines), you may need the following extra steps:
- Open the `View` menu from the top toolbar
- Click the `Maven Projects` button in the `Tool Windows` drawer
- Click the `Reimport all Maven Projects` button at the top of the maven projects view (top left button that looks like a refresh symbol)
- Windows firewall may ask for permission to let maven through, as maven is trying to download things off the internet
- Click allow on any prompts windows gives you 
- Let maven download the items and build
- Attempt to run the project once again

You should now be able to verify if the project is running by navigating to `localhost:8080` via your browser's URL bar.

## Establishing Connection to Database Through IntelliJ
If you are running a recent version of IntelliJ Idea (I am using 2017.2.4), it is possible to connect your IDE to your database to easily manage your schemas and data. To do this, follow these steps:
- On the right hand side of your IDE, you should see a a tab for `Database`. If you don't see it, navigate to `View > Tool Windows > Database`. This will display a tool window docked to the right of your editor window.
- To connect to your MySQL database, click the green + symbol at the top of the tool window. Then select `Data Scource > MySQL`.
- In the `Data Sources and Drivers` window that is shown, use the following fields:
```
Host: localhost
Port: 3306
Database: db_example
User: springuser
Password: password
```
- If at the bottom, a small message is shown to download something, do it!

Voila! Should be all set up!

## Using ngrok
ngrok is an awesome tool that allows you to expose your local server to the internet. This can be useful for product demos or in cases where you need to test the application as if it were hosted publicly. You can download it [here](https://ngrok.com/download).

After the installation, unzip the downloaded file. In the terminal or command prompt, navigate to the file and run the following command:
```
ngrok http 8080
```

When you start ngrok, it will display a UI in your terminal with the public URL of your tunnel and other status and metrics information about connections made over your tunnel.

```
ngrok by @inconshreveable
  
Tunnel Status                 online
Version                       2.0/2.0
Web Interface                 http://127.0.0.1:4040
Forwarding                    http://92832de0.ngrok.io -> localhost:80
Forwarding                    https://92832de0.ngrok.io -> localhost:80
  
Connnections                  ttl     opn     rt1     rt5     p50     p90
                              0       0       0.00    0.00    0.00    0.00
```

Anyone who can guess your tunnel URL can access your local web server unless you protect it with a password. You can make your tunnels secure with the -auth switch. This enforces HTTP Basic Auth on all requests with the username and password you specify as an argument.

```
ngrok http -auth="username:password" 8080
```