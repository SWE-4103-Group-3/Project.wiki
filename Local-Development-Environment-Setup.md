## Installing IntelliJ IDE
<img src="https://pbs.twimg.com/profile_images/803204448675856388/6eqoPNuy.jpg" width="128" align="right" />
JetBrains offers their complete development suite to students free of charge. Navigate to https://www.jetbrains.com/student/ and sign up with your UNB email. Once verified you will have access to the JetBrains suite. Download and install the IntelliJ Idea IDE.

## Setting up the Project
- Create a new project with the "Check out from version control" and select the GitHub option
- Click the "create api token" and login
- Hit next and select the SWE-4103-Group-3 repo and select clone
- Checkout the correct branch if you're not already on it
- The "Develop" branch is probably what you want.
- You may be able to do so in Intellij itself, or you could do so from Git Bash (see https://stackoverflow.com/questions/1783405/how-do-i-check-out-a-remote-git-branch)

- You will probably need to add the JDK (Java Development Kit) as the project SDK if Intellij can't find it (should be a yellow warning bar near the top of the editor, you'll have to manually find the file on your computer and point Intellij to the correct location)
- If you've never compiled/ ran java code on this machine then you may have to download it. Google "Java SDK <Your OS> install" to install it, and after installing point Intellij to wherever you installed it to
- Attempt to build the project (Select "Build Project") from the top menu
- Attempt to run the project by opening TrackerApplication.java and right clicking inside the editor and selecting run. If this option does not appear (and likely won't on windows machines), you may need the following extra steps:

- Open the "View" menu from the top toolbar
- Click the "Maven Projects" button in the "Tool Windows" drawer
- Click the "Reimport all Maven Projects" button at the top of the maven projects view (top left button that looks like a refresh symbol)
- Windows firewall may ask for permission to let maven through, as maven is trying to download things off the internet
- Click allow on any prompts windows gives you 
- Let maven download the items and build
- Attempt to run the project once again

You should now be able to verify if the project is running by navigating to localhost:8080 via your browser's URL bar. If you see some text and not an error message, you've performed the setup correctly.
