Whenever the code changes, it needs to be tested that the changes do integrate well with the already existing code base. This is done in [integration testing](Integration-Testing) and these tests are run automatically whenever the new code is added to the system. In fact, only when all tests pass, the new code is added.

The following is tested when pushing new code:
* Succesfully building on following OSs:
  1. Ubuntu 
  2. Mac OS (temporarily disabled)
* Succesfully passing static analysis tests (dialyzer)
* Successfully passing unit and integration tests (`make test`)


