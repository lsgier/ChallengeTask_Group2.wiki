I propose the following testing strategy/framework:

+ Why test?

On the one hand software quality has an influence on the final evaluation of our project, on the other hand software testing is the best and most reliable way to ensure quality and reliability. I'd really like to come away from the "we test because we have to" mindset towards writing qualitatively good tests which hopefully make our life easier as the project goes on and the code gets more complex.

+ What to test?

Basically as much as possible. Writing tests for getter and setter methods is in my opinion overkill, but everything above that should be tested. Because this results in a lot of testing code, everyone should write their own tests for what they wrote.

+ How to test?

Basic isolated tests can be done with JUnit (there's a tutorial under References). Since JUnit only works with isolated classes/systems (which is not the case in our distributed p2p system), we use an additional mocking framework, called "Mockito" (also a tutorial under References). This allows us to do testing for the distributed parts as well by using Mockito to abstract away specific implementation code and dependencies. Mockito can be combined with JUnit, which means the testing methods are still written with JUnit, but Mockito helps with the above mentioned issues.

Regarding foler/package structure and naming conventions: Naming the following way makes sense (also done like that in TomP2P):

src/main/challengetask/group02/...

Let's say we have a package called "fs-structure" in the above directory:

src/main/challengetask/group02/fs-structure/...

The corresponding testing code is being placed into the following folder:

src/test/challengetask/group02/fs-strcture/...

If the class we want to test is called "Files.java", we name our testing class "FilesTest.java", we just add "Test" at the end of the name.

+ References

JUnit tutorial:
- [http://www.vogella.com/tutorials/JUnit/article.html](http://www.vogella.com/tutorials/JUnit/article.html)
Mockito tutorial:
- [http://gojko.net/2009/10/23/mockito-in-six-easy-examples/](http://gojko.net/2009/10/23/mockito-in-six-easy-examples/)
- [http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html#1](http://docs.mockito.googlecode.com/hg/latest/org/mockito/Mockito.html#1)