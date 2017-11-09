## Preface
Testing is important, and we should strive to have good code coverage (i.e. most lines of code we write get hit in some test), as well as tests that actually correctly test our desired functionality. If write tests that hit every single line of code but don't actually check if things are going smoothly, what's the point? We need to have both.


Tutorial used: 
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-testing.html


## What are we testing?

With our springboot tests, we're concerned with the correct functionality of the code and configuration files we ourselves have written and it's correctness. One such test would be in the data layer, making sure our schema is setup right, making sure we can Create, Read, Update & Delete all entities, etc. Beyond that we have the actual Java code itself. We want to look at the functions we have created and how we can test them. I don't believe we need to test the getter and setter methods in each class, so we can ignore all entity classes. Our repository classes just extend existing code written by the authours of springboot and others, and we can assume they are tested well so we don't have to test those. So next, we have our controller methods. This is the bulk of our server-side testing. We want to make sure when hit some page, we get back an expected response from the server, and that when we submit some data it will get correctly saved. Those kinds of tests will be most common in our test suite, however they will not be the only type. The idea is, **every single request mapping should have at least one test that hits it, multiple if there is complicated logic in the mapping**

## The Springboot testing framework

Thankfully, Springboot provides us with lots of tools to do our testing. One of the most useful is the `MockMvc` class. This allows us to "Mock out" our server, and including it with it's accompanying `@AutoConfigureMockMvc` annotation on the class declaration will do a lot of the spring configuration heavy lifting for us (it's magic, don't worry). 
- In our test class, we instantiate an instance of the `MockMvc` class. This is what we use to perform actions, in the form of HTTP requests.  
- [More here](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-testing.html#boot-features-testing-spring-boot-applications-testing-autoconfigured-mvc-tests)

The way we denote a test, beside it being inside of our `TrackerApplicationTests` class, is with the `@Test` annotation. Putting this annotation above a method tells Spring that this is a test, and therefore it should be able to be ran on it's own, as well as added to the "all test" suite, which runs all of the tests with the aforementioned annotation. Other methods in the class without this application will not be invoked unless called in a method with the @Test annotation (these are often convenience methods to save repeating lines of code).

## How to name a test

Conventions lead to a consistent code style, which benefits developers by allowing them to settle in to an expected pattern for reading and writing code. Here we will always use a convention to name our tests: what do we expect to happen or what should happen. For example, if you're writing a test to instantiate some object in Java and then save it in the database, you should name it something like `shouldSaveMyObjectToDatabase` or something similar, and stick to this general theme no matter what you're testing.

## Using MockMvc

Lets introduce this with an example.

    
    @Test
    public void shouldHit404() throws Exception {
        this.mockMvc.perform(get("/thisdoesnotexist"))
                .andDo(print())
                .andExpect(status().is(404));
    }
    
In the above example, we can see we use the mockMvc class to start a chain of methods. We call the mockMvc's `perform` method, passing as a parameter the "Request Template". The Request template is simple in this case, and consists of two parts. What kind of HTTP request method we want to use, ([More info here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods))  and what URI (path) the request should hit. Don't get caught up in the somewhat strange Java syntax here, we only need to know how to use what we're given and not the underlying code structure. So here we will use the HTTP request method "GET" and the path "/thisdoesnotexist". As you can guess, that path isn't a real one for anything in our application. So great, we have our request set up. But if we just perform our action and then nothing, we haven't really tested anything. We made sure our application didn't crash or throw an exception because if it did the test would be automatically failed, but we need to expect something to make sure that it actually does do something and that something is what we want. We will take an intermittent step here and chain on the `andDo(print())` call, to print out to the console what's happening so we can see what's going on for debugging purposes when/if the test fails. But next we will tell the test what it should get. In this case since our mapping doesn't actually exist, we tell the test to ` .andExpect(status().is(404))` which is exactly what it reads like in plain English, expect a status of 404, or not found. If the status that was returned is indeed 404, the test passes. If not, it fails

###  **TL;DR?**
- You need to tell the Spring test where to go
- You don't need to, but should, tell it to print out what happened
- You then need to tell Spring what you expect to happen, and if it does the test will pass.

## Assertions
We often want to tell Spring "Make sure this condition is true. If it isn't, there's something wrong so the test should fail."
- We use assertions to do this. Assertions are a simple concept, and compact this one statement into one more human readable form:

``` 
    if (condition == true) {
        // The result we expected is here! everything is ok, keep going
    } else {
        // Uh oh, we didn't expect this. We need to fail the test because something is wrong
        test.fail(); 
    }  
```
So we would often do something like: `assertTrue(num1 = num2)` or `assertNull(myNullObj)` etc., and we are provided these methods by **JUint**, a popular java testing framework. However, we're using another tool on top of this called **AssertJ**. AssertJ makes our assertions even more human readable. Let's compare: 

- JUnit : `assertEquals(someObject, someOtherObject);`

- AssertJ : `assertThat(someObject).isEqualTo(someOtherObject);`

When using our AssertJ, we always follow the same general format: `assertThat(something).isSomething` or `assertThat(something).hasSomething` or `assertThat(something).doesNotHaveSomething`, etc.  

## With Mock Users
Since we use spring authentication, all of our endpoints are protected. Simple add the `@WithMockUser` tag before each test that needs authentication. By default, the user has a username `user` and password `password`.

## What to take away from all these words
Testing in SpringBoot is streamlined, especially with the technologies we're using. Everyone should be able to follow examples and plug their own desired functionality with little effort. Follow the examples and ask teammates for help and it should come easily.