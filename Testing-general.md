# Testing

There are good [standards for software testing](http://www.softwaretestingstandard.org/) in general. Here we apply this to testing Erlang programs. We try to focus on definitions and processes seperately.

### Test

A test verifies or validates a certain requirement. There are functional requirements and non-functional requirements that can be tested. Functional requirements state something about the functionality of the software under test (SUT), for example: _A miner that receives a valid block that extends its chain should add this block to its chain._ A non-functional requirement states something about other properties of the system, such as memory usage, robustness, security, user friendlyness, etc. Terminology we sloppily use is that we verify requirements for functional requirements and that we validate requirements for non-functional requirements.

Tests in this part of the wiki refer to **verifications of functional requirements**.

All these tests should be automatically executed and should have an outcome **pass** or **fail** without any user intervention to check that outcome.

### Debugging

Testing and debugging go together, but are different activities. In debugging, you have a failing test case and try to find out why the test case failed. This may allow changing the test case or adding log messages to test and/or code. All with the purpose of finding out why a test fails.

After that debugging is finished, the code **and the test** should be _free of any debug outpus and log messages to the console_. This is important, because when you as outsider run tests, you just want to see all tests that are run with **pass** behind it. If you see **fail** you know something is wrong. If you have 2000 lines of text inbetween, you will simply not be able to understand what is wrong with these tests, even if it says **pass** in the end.

Thus, tests do in general not run in debug mode! If you experience you really need for example lager:debug/2 messages  enabled in your code during testing, then you are either debugging or running integration tests. In integration tests you have no clue what the environment is doing to your tests and when your test fails, the test outcome itself is insufficient to find the root cause. Having a log file in integration testing (common test does that for us), makes sense.
