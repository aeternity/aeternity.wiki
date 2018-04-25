The purpose of system testing is to make sure the system as a whole works. That means that we want at least 3 nodes running, preferably on different platforms (OS and architecture). These nodes should be able to perform the basic operations, such as mining blocks, synchronizing blocks, handling transactions, etc.

We establish this using docker. First read the information on [how to work with our docker images](https://github.com/aeternity/epoch/blob/master/docs/docker.md).

```shell
$ docker build . -t aeternity/epoch:local
```

The API used in these tests (apart from building and starting) is purely the web interface. We use a mining algorithm that can mine very fast, such as lean16 or so. In the [User Acceptance Test](User-Acceptance-testing) the real miner will be tested.

How to download and prepare dependencies of the system tests:
```shell
$ make system-test-deps
```

How to run the system tests:

```shell
$ make system-test
```

How to keep the docker containers and networks created during the tests:

```shell
$ EPOCH_DISABLE_NODE_CLEANUP=1 make system-test
```

# Running Specific Tests

To run a specific suite, use the `SUITE` variable with make. The variable automatically adds `_SUITE` to the given argument so no need to add it yourself:

```shell
$ SUITE=aest_sync make system-test
```

To run a single test, use the `TEST` variable with make. This can be used with or without the `SUITE` variable (but might match several cases with the same name in multiple suites in that case):

```shell
$ SUITE=aest_sync TEST=new_node_joins_network make system-test
```

# Testing Ideas

1. The nodes in the system should be able to connect to its peers.
   1. If the node has been back-listed by the peers before, then we are able to re-connect after X

2. Each node should be able to mine a block and add it to the chain of the system.

3. If one node disconnects, a fork is created, that is 
   1. discarded when re-connecting to the other nodes if other chain has more PoW (exact requirements to be added)
   2. Accepted by the other nodes if this fork has a larger PoW (exact requirements to be added)

4. Each node is able to 
   1. Post a spend transaction that is occurring in the chain.
   2. Pay a fee for a spend transaction.
   3. Collect a transaction fee by mining.

5. We can access all endpoints specified in the swagger.yaml file with expected results.
   (This needs further refinement)

6. A node that is stopped for 5 minutes (enough to create additional blocks on the chain) should be able to restart and satisfy 1, 2 and 5 above.

7. A node that sends invalid data to other nodes is black-listed.

   