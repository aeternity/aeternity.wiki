
There are good [standards for software testing](http://www.softwaretestingstandard.org/) in general. Here we apply this to testing Erlang programs. We try to focus on definitions and process seperately.

## Test

A test verifies or validates a certain requirement. There are functional requirements and non-functional requirements that can be tested. Functional requirements state something about the functionality of the software under test (SUT), for example: _A miner that receives a valid block that extends its chain should add this block to its chain._ A non-functional requirement states something about other properties of the system, such as memory usage, robustness, security, user friendlyness, etc. 

Tests in this part of the wiki refer to **verification of functional requirements**.

All these tests should be automatically executed and should have an outcome **pass** or **fail** without any user intervention to check that outcome.

## Debugging

Testing and debugging go together, but are different activities. In debugging, you have a failing test case and try to find out why the test case failed. This may allow changing the test case or adding log messages to test and/or code. All with the purpose of finding out why a test fails.

After that debugging is finished, the code **and the test** should be _free of any debug outpus and log messages to the console_. This is important, because when you as an outsider run tests, you just want to see all tests that are run with **pass** behind it. If you see **fail** you know something is wrong. If you have 2000 lines of text inbetween, you will simply not be able to understand what is wrong with these tests, even if it says **pass** in the end.

Thus, in general **tests do not run in debug mode**! If you experience you really need for example lager:debug/2 messages  enabled in your code during testing, then you are either debugging or running integration tests. In integration tests you have no clue what the environment is doing to your tests and when your test fails, the test outcome itself is insufficient to find the root cause. Having a log file in integration testing (common test does that for us), makes sense.

## Quality management versus developer convenience

As a quality manager you want to know that the software you deploy does not break the system. As a developer you want to be sure your code does not break things and then quickly continue with the next development task. This gives _some friction_ if adding code to the master repository needs to be assured at the highest quality level. The solution we envision is to run a test suite with every pull request ([Continuous Integration](Continuous-Integration)). These tests are assumed to have already been run at the developer machine and should only in rare cases detect anomalies. 

The test suite for a pull request should take at most some minutes. What should be tested is that the new software integrates with the existing code base [Integration Testing](Integration-Testing). We test that a few nodes can be started, that we can mine a block and get this block to the other nodes via the synchronization protocol, etc. We also test that the logs demonstrate that some good activity is going on and some bad activity (error reports) are not visible. If this test suite fails, it is of little help other than by its logs to determine what went wrong. Therefore, there is a suite of tests on lower level (not http requests, but smaller units in the system). We call this suite: [**Unit Tests**](Unit-Testing). The unit tests typically run at most a few seconds each and mock everything outside the unit that is tested. Because this test suite runs rather quickly, we also include these tests in the Continuous Integration testing.

Due to mocking the right parts, some things can be tested in unit tests rather quickly, but take rather long in a real system. For example, testing that the target difficulty goes up when mining is fast and goes down when mining is slow, can be simulated with a very fast miner, but takes a long time in the real system. For this we have a third level of tests that we do run for 4 hours consecutively on the latest master commit: [**System Tests**](System-Testing). If one of these tests fails, there are a number of commits that can be causing it and analysis is more expensive than for integration testing.


## Test levels

The [V-model](https://insights.sei.cmu.edu/sei_blog/2013/11/using-v-models-for-testing.html) development model is well known in software engineering. Do not confuse this with the waterfall model. The V-model is not a process model! The V-model describes the relation between design activities and validation activities. From this, the idea of **test levels** arises.

[[images/Traditional-V-Model.jpg]]
(Source: sei.cmu.edu)

We validate the user requirements by running a **Test Net** in which we have real users use our system. This is more validation than verification, since there is no specification of what it precisely should do. Our validation outcome is based upon monitoring the system (exometer) as well as feedback from the user community. We typically look at scalability issues and ease-of-use.

We validate the system requirements by running a [**User Acceptance Test**](User-Acceptance-testing) against a set of Aeternity nodes configured for this purpose. The tests mimic user behaviour via the external HTTP API. In addition we introduce [**System Tests**](System-Testing) that run each four hours to see if a cleanly build system behaves correctly.

We validate the architecture as well as the design in the same way, by running [**integration tests**](Integration-Testing) on a small set of nodes. (Typically this is what Circle CI is running for us.)

We validate basic code blocks by [**unit testing**](Unit-Testing). In Erlang one can consider a software unit as a piece of software than runs in separation: without links to external software parts nor communicating to other processes or disk. In other words, a piece of software in which all side-effects are contained. Controlling side-effects may be done by mocking the behaviour of these external interactions. Think of it like this: When a unit test fails, it is absolutely sure that it needs to be fixed within the unit. If the fix requires some change in a different part of the code, then you did not run a unit test.


