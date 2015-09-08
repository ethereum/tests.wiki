#### Random test generation
You could create random (fuzzed) tests by using testeth tool:

```
testeth -t <TEST_SUITE> --createRandomTest
```

It will generate you a random (fuzzed) test for the given test suite and then output it directly to the console. Supported test suites are: **_StateTests_, _RLPTests_, _BlockChainTests_, _TransactionTests_.**

You could check already generated random test by using command 

```
testeth -t <TEST_SUITE> --createRandomTest -checktest <TEST>
```
where <TEST> is either a path to file.json with test or a stream of test data.
--createRandomTest just indicate that testeth is working in fuzz test mode.


Additionally you could fill a test filler with this tool
```
testeth -t <TEST_SUITE> --createRandomTest -filltest <TEST>
```
where <TEST> is either a path to file.json with test filler or a stream of test filler data.
Test filler contains instructions on how test should be generated. But you don't need to worry about this, you could use a client testing tool for random tests.

#### Test Script
There is a helpful tool to run tests automatically:

https://github.com/winsvega/ethereum-scripts/blob/master/fuzztest/test.sh

Just **modify** your **clients paths** accordingly in **test.sh** and you could use this tool with testeth.
Now what are the features. This tool calls testeth to generate test for the given Test Suite and then pass the result to testeth(cpp), ethtest(go), python so to check it.

```
./test.sh -t <TEST_SUITE> --cpp --go --python
```
This command run a test simulation for defined clients. If no clients defined it will try to test all clients. You could select which clients to test by providing _**--cpp, --go, --python**_ option.

you could add a debug option to the command line:

```
./test.sh -t <TEST_SUITE> --debug
```
to see more information on how clients are passing random tests.
run ./test.sh --help for more information.

You could run multiple ./test.sh with different options simultaneously on threads. But it will still might use non thread safe operations from testeth. So on some test suites wrong test might be produced, but those tests are actually correct. You could check whether it is correct test or not by using 

https://github.com/winsvega/ethereum-scripts/blob/master/fuzztest/clearGhosts.sh

script that checks test correctness and remove correct tests that was marked as incorrect due to the thread operations in testeth. It should be executed when no testeth is working.

Make sure that **clearGhosts.sh** and **test.sh** are in the same directory and that
RESULTS_DIR in clearGhosts.sh is equal to LOG_DIR in test.sh