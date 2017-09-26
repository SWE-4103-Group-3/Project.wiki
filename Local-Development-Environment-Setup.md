1. Install Intellij
Go here: https://www.jetbrains.com/student/ and sign up with your unb email, once verified you should be able to download all or some of the Jetbrains software Suite

2. Create a new project with the "Check out from version control" and select the GitHub option
3. Click the "create api token" and login
4. Hit next and select the SWE-4103-Group-3 repo and select clone
5. Checkout the correct branch if you're not already on it
The "Develop" branch is probably what you want.
You may be able to do so in Intellij itself, or you could do so from Git Bash (see https://stackoverflow.com/questions/1783405/how-do-i-check-out-a-remote-git-branch)

6. You will probably need to add the JDK (Java Development Kit) as the project SDK if Intellij can't find it &nbsp; (should be a yellow warning bar near the top of the editor, you'll have to manually find the file on your computer and point Intellij to the correct location)
7. Attempt to build the project (Select "Build Project") from the top menu
8. Attempt to run the project by opening TrackerApplication.java and right clicking inside the editor and selecting run. If this option does not appear, you may need the following extra steps:
<div class="margin-left:15px">
<p> Open the "View" menu from the top toolbar </p>
<p> Click the "maven projects" button </p>
<p>  Click the "Reimport all Maven Projects" button at the top of the maven projects view </p>
<p> Windows firewall will probably get mad because maven is trying to download stuff </p>
<p> Click allow on any prompts windows gives you </p>
<p>  Let maven download the items and build </p>
</div>