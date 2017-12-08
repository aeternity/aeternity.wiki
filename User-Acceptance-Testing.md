# User acceptance testing

Although the terminology might be a bit confusing, we test system requirements in the user acceptance testing phase.
For this we need an infrastructure with quite some miners, but few enough to make sure we can contribute with a mined block in, say, an hour. We refer to this as the test-net. If we can connect our updated miner software to a test-net in a user acceptable way, then we assume it will also work for the main net. It is important that the test-net has miners that run the same release software as miners on the main net as well as some other versions (which is also possible on the main net).

The API used in these tests (apart from building and starting) is purely the web interface.

Typical requirements we should test:

1. A user clone or pull of the master branch of the repository should build using `make` without errors.
2. A user clone or pull of the master branch of the repository should run `make test` without errors.

3. A user downloaded or created production package (`make prod-package`) that is correctly configured against a test net will:
   1. Will be able to connect to the test net and show the correct top block of the test net.
   2. Will be able to mine a block and add it to the chain of the test net (within an hour).
   3. If disconnected from the test net, a fork is created, that is discarded when re-connecting to the test net (we assume the test-net to have more mining power than a single miner).

4. A user downloaded or created production package is by running for one hour able to:
   1. Post a spend transaction that is occurring in the test-net chain.
   2. Pay a fee for a spend transaction.
   3. Collect a transaction fee by mining.

5. A user can access all endpoints specified in the swagger.yaml file with expected results.
   (This needs further refinement)

6. A user should be able to stop the miner and restart it after 15 minutes with the effect that 3.i, 3.ii and 5 above hold.
   

 