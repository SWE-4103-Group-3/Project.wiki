Spring Boot comes with a default logging implementation which uses `slf4j` (Simple Logging Facade 4 Java). Facades are often used for logging as they allow you to abstract away from the implementation. If your team wants to switch logging implementations, they don't have to replace every logging statement.

## Logging Levels
`slf4j` implements five logging levels. They include:
1. error
1. warn
1. info
1. debug
1. trace

For every logging statement, the appropriate levels should be used. Here is a [link](http://thejoyofcode.com/Logging_Levels_and_how_to_use_them.aspx) that talks more logging levels. 

## Creating a Logger
A logger should be created in each file and should never be shared. This is important as logging frameworks give you the ability to turn on and off loggers by file name. If `This.java` uses the logger from `That.java`, then you cannot control the logging levels in `This.java`.

To build a logger, use the provided LoggerFactory static method:
```
private static final Logger LOG = LoggerFactory.getLogger(ClassNameGoesHere.class);
```

## API
`slf4j` uses a simple API. When logging objects or primitive types, `slf4j` allows for simple formatting using placeholders. It is important to use placeholders and they greatly increase logging performance.
```
LOG.debug(user.getUsername() + " just logged in!"); // Not good!
LOG.debug("{} just logging in", user.getUsername()) // Good!
```

[Here](https://www.slf4j.org/faq.html#logging_performance) is an explanation why you should use placeholders!

The simple api:
```
LOG.error(...);
LOG.warn(...);
LOG.info(...);
LOG.debug(...);
LOG.trace(...);
```

## Configuration
By default, `slf4j` implements `logback`, a common Java logging framework. `logback` looks for `logback.xml` in the classpath for configuration information.

Here is the current file we are using:
```
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <logger com.unb.tracker.web.CourseController" level="debug"></logger>

    <root level="info">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

### Appender
The first thing defined is an appender. The two types of common appenders are console appenders and file appenders. For our project, a console appender is fine as we are not in a production environment. One may specify as many appenders as they want, just make sure you give them different names.

### Logger
Loggers specify the class and the logging level. They may also specify the specific appender to be used; however, this is not necessary as the `root` defines a console appender. This is how we can control what specific classes & levels are allowed to send information to the appenders. This is an amazing tool to use when debugging large projects. In this example, `debug` logging is turned on in the `CourseController` file.

Furthermore, `logback` uses inheritance when turning loggers on and off. For example, `name="com.unb.tracker.web"` specifies anything in the web package.

### Root
The root element is simply and logger which captures all loggers. This is used to set the default logging level.