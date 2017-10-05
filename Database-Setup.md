# Database Setup for Linux/macOS
## Download Run MySQL Installer
Install MySQL. I used [this tutorial](https://www.if-not-true-then-false.com/2010/install-mysql-on-fedora-centos-red-hat-rhel/) but I skipped the "secure" part near the end. Make sure to change the root user password in MySQL. Create the Spring user `springuser` with password `password`

## Initializing Database
Run the following SQL:
```
CREATE DATABASE db_example; #This will create the database used by the project.
CREATE USER 'springuser'@'localhost' identified by 'password'; #Creates the user
GRANT ALL ON db_example.* to 'springuser'@'localhost'; #Gives all the privileges to the new user on the newly created database
```

In `application.properties`, you will need to set the `spring.jpa.hibernate.ddl-auto` property to `create` the first time you launch the application, but after that you will want to set it to `update` so it doesn't wipe the db each time you launch.

Launch the application and navigate to `http://localhost:8080/add/?name=First&email=someemail@someemailprovider.com` in your browser. You can change the name and email parameters to any valid string, and you should see a `saved` message displayed on screen.

Navigate to `http://localhost:8080/all`. You should see a list of anything you made by accessing the previous link.

#### You should now be able to launch the application and add to/query the databse!

# Database Setup for Windows
## [Download MySQL Installer](https://dev.mysql.com/downloads/installer/)
Download the MySQL installer from the Generally Available Releases tab (5.7.19 at time of writing). I used the first link (web installer) but it shouldn't matter which you use.

## Run MySQL Installer
You will need admin privileges on your machine. Simply run the file that you downloaded, you will need to agree to the terms and services.
Select 'Custom Install' and select MySQL Server and MySQL Workbench
Next, you will need to configure the MySQL Server: 
   - Select 'Standalone MySQL Server' and click next
   - Make sure Config Type is set to 'Development Machine' and the TCP/IP Port is 3306. Click next
   - The root password is not important, set it to whatever you wish. Create a user with username "springuser" and password "password". Keep the role as DB Admin. Click next.
   - You can configure the SQL server as a service if you wish, this is not important. 
   - Proceed to Apply Configuration and click 'Execute'. After this is finished, complete the installer and start MySQL Workbench

## Initialize Database
You should be using the latest version of the develop branch for this tutorial.
   - From MySQL Workbench, click 'Database' from the toolbar and click 'Connect to Database'
   - Leave fields at default values, and click 'Ok', you will then be prompted to enter the root password you created during the installer
   - In the Query box, type the command `CREATE DATABASE db_example;` and execute the command (lightning bolt icon)
   - In the output box, you should see a message that the command was successful

In `application.properties`, you will need to set the `spring.jpa.hibernate.ddl-auto` property to `create` the first time you launch the application, but after that you will want to set it to `update` so it doesn't wipe the db each time you launch.
   
   
#### You should now be able to launch the application and add to/query the database!