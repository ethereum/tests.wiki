Blockchain tests are found int `/BlochchainTests`  The Goal for the these test is to see if the clients can correctly process a blockchain. Some of the tests contain invalid blocks. In those case clients should only add the valid block to their blockchains.

# Format
```
{
  "lastBlock": "..",
  "blockchain": []
}
```

`lastBlock` contains the hash of the last valid block in the chain.    
`blockchain` A sequencial list of blocks.

# Generating
getting the blocks for `blockchain` was by installing [edt](https://github.com/wanderer/edt) and running `bcm export -c` which will dump cpp-ethereum's current blockchain.