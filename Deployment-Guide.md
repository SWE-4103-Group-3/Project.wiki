## Preface
This guide is intended for developers to understand how to build and deploy the project to a linux server. 

**NOTE** : this was originally written for a CentOS VM, as it's what I am most familiar with.


Guides used: 
https://www.linode.com/docs/databases/mysql/how-to-install-mysql-on-centos-7
https://www.mkyong.com/spring-boot/spring-boot-deploy-war-file-to-tomcat/

## What's deploying?

To put it simply, deploying is the set of activities that are required for the software project to be released to the world. Up until this point, the project has only been executed via your IDE and never as a standalone application. There are a variety of activities involved in making a release.

## Branches and Tags

We'll want to deploy our code from a branch that has all of our code in a stable, documented state (not sure what branch this will be yet). We'll use a git tag which is a lightweight way of marking a certain point in history, in our case our release.

## The executable

Obviously the goal is to have some form of program that can be run on a remote server independently, without the need for another large wrapper program (the IDE) to launch it. We will need to have an executable for this. So we need to have some file that we can call as an executable, but how will we make it?

### The build

Fortunately, a lot of smart people have figured this out for us. There are some plugins for Spring to work with Maven, a tool for managing dependencies (other files that we need to be able to do stuff with our project) and "building". Maven allows us to convert our source code to an executable form (compiling it) with a single command, and a chunk of `xml` configuration in our pom.xml file, which stands for *Project Object Model* and is the fundamental representation of the project's configuration as far as building and dependencies. 

The guides I used to set up our project to be able to be build can be found here: 

https://docs.spring.io/spring-boot/docs/current/reference/html/build-tool-plugins-maven-plugin.html
https://www.mkyong.com/spring-boot/spring-boot-deploy-war-file-to-tomcat/

After all of our xml is copied over from that guide, we can run a single command to build the project: 

`mvn package` 

Maven will automatically run our tests (because if you're tests aren't passing, you shouldn't be deploying) and then create an executable in the /target folder.

## Running it

We can then run our newly created .war file with the `java -jar <your file name>` command

## Deploying it on a server

This is great, but you probably don't want this running on your machine hogging resources. So we need to deploy it to somewhere, and we'll use a Linux server. The steps for this are as follows:

1. Choose your OS and create the server somewhere (I made a CentOS vm on my machine when I was testing this)
2. Gain access to the server
    - If your server is command line only (most are, a GUI shouldn't be necessary on a server), it's often best 
    to SSH via your terminal on your machine (this is my experience at least, you have more features if you do 
    this) 
3. Install mySQL and Java
    - You need to ensure you actually install mySQL and not MariaDB, as our project is configured for mySQL, but 
    the package managers on redhat based systems will install mariaDB if you try to simply install mySQL

    - Install and configure mySQL secure as well
4. Start the mySQL service and set up the database
   - Need to create db, create springuser, grant **ONLY THE NECESSARY PERMISSIONS**
5. Send the .jar or .war executable to the server and execute it 
6. Congratulations! You have done a basic deploy. 
