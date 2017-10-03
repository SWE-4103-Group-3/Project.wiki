# Fetch
You should be using the latest version of the develop branch for this tutorial

# [Download MySQL Installer](https://dev.mysql.com/downloads/installer/)
Download the MySQL installer from the Generally Available Releases tab (5.7.19 at time of writing). I used the first link (web installer) but it shouldn't matter which you use.

# Run MySQL Installer
(You will need admin privileges on your machine)
Simply run the file that you downloaded, you will need to agree to the terms and services.
Select 'Custom Install' and select MySQL Server and MySQL Workbench
Next, you will need to configure the MySQL Server: 
   - Select 'Standalone MySQL Server' and click next
   - Make sure Config Type is set to 'Development Machine' and the TCP/IP Port is 3306. Click next
   - The root password is not important, set it to whatever you wish. Create a user with username "springuser" and password "password". Keep the role as DB Admin. Click next.
   - You can configure the SQL server as a service if you wish, this is not important. 
   - Proceed to Apply Configuration and click 'Execute'. After this is finished, complete the installer and start MySQL Workbench

# Initialize Database
   - From MySQL Workbench, click 'Database' from the toolbar and click 'Connect to Database'
   - Leave fields at default values, and click 'Ok', you will then be prompted to enter the root password you created during the installer
   - In the Query box, type the command 'CREATE DATABASE db_example;' and execute the command (lightning bolt icon)
   - In the output box, you should see a message that the command was successful

### You should now be able to launch the application and add to/query the databse!
You will need to have the 'spring.jpa.hibernate.ddl-auto' set to 'create' the first time you try to hit the db, but after that you will want to set it to 'none' so it doesn't wipe the db each time you launch