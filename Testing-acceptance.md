# User acceptance testing

Although the terminology might be a bit confusing, we test system requirements in the user acceptance testing phase.

Typical requirements we should test:

1. A user clone or pull of the master branch of the repository should build using `make` without errors.
2. A user downloaded or created production package (make prod-package) that is correctly configured against a test net will:
   * Will be able to connect to the test net and show the top block of the test net.
   * Will be able to mine a block and add it to the chain of the test net (within an hour??).
   * If disconnected from the test net, a fork is created, that is discarded when re-connecting to the test net.

 