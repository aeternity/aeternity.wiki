In Erlang you would typically call three things a unit in the context of unit testing: a function, a module and a process (or rather the code a process runs). A Unit test suite is a collection of tests that describe which unit they address and then provide a reasonable coverage over that unit. If the unit depends on other parts, such as file system, libraries, etc, then those might be mocked (i.e., be replaced by code that is predictable and repeatable).

We aim for having a unit test suite for each module, because very often our functions are too little and simple to spend a complete unit test suite on and our processes are mainly contained in one module with some library modules to build upon.

**If a unit test fails, then we know that the error is in that module**

Best practice is when unit tests are side effect free. That is, when you run the test, you always get the same result. That means that one may need to mock the parts that can influence the outcome of a test. For side-effect free, or pure, functions, this is no issue. For processes however, or functions that interact with the operating system or other parts of the system, this is highly relevant.


## Running unit tests

We place our unit tests in a directory called `test`, for example, unit tests for modules in the  `aecore` application are in [`apps/aecore/test`](../tree/master/apps/aecore/test/).

Running all unit tests in the project can be done by
```
make eunit
```
It will automatically search in all `apps/*/test` directories after files named `*_tests.erl` which are considered containing Eunit tests. Note that it is important to name the unit tests with the same name as the Erlang module in order to have the tool chain recognize them. Thus an Erlang module called M.erl in `apps/*/src/` shall have a module called M_tests.erl in `apps/*/test/`.

Unit tests can be run per tests file, for example
```
make eunit TEST=aec_peers
```
will run the unit tests in [`apps/aecore/test/aec_peers_tests.erl`](../tree/master/apps/aecore/test/aec_peers_tests.erl).

Note that we also have a directory [`test`](../tree/master/test/) on the top level. One should NOT put Eunit tests in there, but only test suites run with common test that test interaction between the different applications in `apps`. In short, this directory is meant for application integration tests.
will run the eunit tests defined in the file [`aecore_tests.erl`](../tree/master/apps/aecore/test/aecore_tests.erl).
