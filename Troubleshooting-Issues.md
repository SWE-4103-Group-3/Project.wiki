## Preface
Having issues? Have you sorted out an issue that you feel others would benefit from knowing how to resolve the same or similar issues? Here is the best place to get through that bump in the road.

## Issues

#### java.lang.ClassNotFoundException: org.apache.commons.lang3.builder.RecursiveToStringStyle when trying to start server
> While troubleshooting, I navigated to `C:\Users\Brandon-PC\.m2\repository\org\apache\commons\commons-lang3\3.1` and looked at the files within `commons-lang3-3.1.jar`. I noticed that the class `org.apache.commons.lang3.builder.RecursiveToStringStyle` does not exist. Looking at the [Apache Commons Lang Javadoc](https://commons.apache.org/proper/commons-lang/javadocs/api-release/index.html), I found that the class `RecursiveToStringStyle` did not arrive until version 3.3.</br>
> Adding the following dependency in `pom.xml` fixed the issue:
> ```
> <dependency>
> 	<groupId>org.apache.commons</groupId>
> 	<artifactId>commons-lang3</artifactId>
> 	<version>3.6</version>
> </dependency>
> ```
> Assuming Apache Commons is using SemVer, using 3.6 in place of 3.1 should not cause any issues.

## Unable to execute schema management to JDBC target .... when trying to start server
> The way our Hibernate works, whenever you switch to a branch that has any potential schema changes, you should set your `spring.jpa.hibernate.ddl-auto=` property to "create" in order to get the changes, otherwise it might fail to launch repeatedly. After running it once in create mode, you can change it back to update.