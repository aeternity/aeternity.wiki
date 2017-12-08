The purpose of integration testing is to ensure that newly added code does not break the system. We run some basic tests on three Erlang nodes These nodes should be able to perform the basic operations, such as mining blocks, synchronizing blocks, handling transactions, etc.

Since the complete collection of integration tests is run at each pull request of new software, the tests have to be able to run in a reasonably short time interval (aim for running the complete suite to completion in 15 minutes or less).

The API used in these tests are Erlang functions, typically tha API of gen servers and the like. We mock the mining algorithm or use one that can mine very fast, such as lean16 or so. 

Typical requirements we should test:

1. Each node should be able to mine a block and add it to the chain of the system.

2. If a fork is created then discarded the fork with lowest PoW (exact requirements to be added)

3. We are able to post a spend transaction that is occurring in the chain.

4. We are able to pay a fee for a spend transaction.

5. We collect a transaction fee by mining.

6. We can start and restart the applications.