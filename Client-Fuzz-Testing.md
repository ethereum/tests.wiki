# Client Fuzz Testing Protocol

This protocol is designed for the ethereum clients that are currently in development:
- CPP Ethereum Client 
- GO Ethereum Client
- PYTHON Ethereum Client

The main goal is to achieve consensus in how the clients provide tools for running tests such as fuzz tests and to define the specification of that tests and tools. So all of the clients would accept input data of the test suite in the defined format and run it.

## Fuzz Testing Tools

Each client should provide a tool which accepts test as a stream of data.
As the fuzz tool return raw test data (in a json format according to the give test suite)
It looks like this:

`$TEST = $(createRandomTest -t <TEST_SUITE>)`  
`$RESULT = $(testtool -t <TEST_SUITE> -test "$TEST")`

Where `testtool` would be the client testing tool. The name is optional. 
The contents of $TEST variable would be same as the contents of .json of `<TEST_SUITE>` (See test types https://github.com/ethereum/tests/wiki).  
Client tool should accept and handle this data of a given test suite then run it and return 0/1 for success/failure.  
It may also print debug messages with exceptions or test trace if needed. 

` `testtool` -t <TEST_SUITE> -test <TEST_DATA>`

## Fuzz Testing Suites

Name of the testing suites is sensitive. Please name your test suites according to the wiki specifiaction. Such are:

**BlockChainTests** - for block tests (https://github.com/ethereum/tests/wiki/Blockchain-Tests)  
**TransactionTests** - for transactions (https://github.com/ethereum/tests/wiki/Transaction-Tests)  
**StateTests** - for state vm tests (https://github.com/ethereum/tests/wiki/State-tests)  
**RLPTests** - fot RLP protocol tests (https://github.com/ethereum/tests/wiki/RLP-Tests)  
**VMTests** - for VM (https://github.com/ethereum/tests/wiki/VM-Tests)  

Please check that your tool successfully execute test on this example:

`wget -q -O - "$@" http://pastie.org/pastes/10245963/download | ./testtool -t StateTests -test`

Where `testtool` is your client test tool.  
`-t StateTests`  - option that declares a test suite "StateTests"  
`-test <TEST_DATA>` - option that accepts raw json data according to the test suite.  
Note: this is only the example for StateTests suite. For the other test suites you may try any according test from the ethereum test folder.(https://github.com/ethereum/tests)

## Fuzz Server

Random tests are generated at so called fuzz server. We run thousands of tests a day with it.
When fuzz test is generated it also executed on each client using the fuzz tool every client provided. In case when the client report diffrent result (e.g returns an error on valid test), the test being stored then analyzed and reported to GIT issues of the client git channel. 




