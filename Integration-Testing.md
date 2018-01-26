The purpose of integration testing is to ensure that newly added code does not break the system. We run some basic tests on three Erlang nodes These nodes should be able to perform the basic operations, such as mining blocks, synchronizing blocks, handling transactions, etc.

For each application there might be some integration tests provided that focus on the integration of processes in that application. The vision is to have tests that integrate a number of different applications in the top level test directory.

Integration tests are executed by common test and are therefore stored in files named `*_SUITE.erl`.
Running all integration tests is done by
```
make test
```
Whereas running one specific integration test is possibly by
```
make test SUITE=apps/aecore/test/aecore_sync
```
which runs all tests in `apps/aecore/test/aecore_sync_SUITE.erl`. (Note that we need to specify the full path.)

Since the complete collection of integration tests is run at each pull request of new software, the tests have to be able to run in a reasonably short time interval (aim for running the complete suite to completion in 15 minutes or less).

The API used in these tests are Erlang functions, typically the API of gen servers and the like. We mock the mining algorithm or use one that can mine very fast, such as lean16 or so. 

Typical requirements we should test:

1. Each node should be able to mine a block and add it to the chain of the system.

2. If a fork is created then discarded the fork with lowest PoW (exact requirements to be added)

3. We are able to post a spend transaction that is occurring in the chain.

4. We are able to pay a fee for a spend transaction.

5. We collect a transaction fee by mining.

6. We can start and restart the applications.