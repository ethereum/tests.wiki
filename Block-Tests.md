## Block tests

Found in `/BlockTest`, the block tests aim is to test the basic veriffication of a block in isolation.

It is based around the notion of executing a single block, described by the `rlp` portion of the test. The previous block is the modified genesis block as described by the `genesisBlockHeader` portion of the test. A set of pre-existing accounts are detailed in the `pre` portion and form the world state of the genesis block. 

It is generally expected that the test implementer will read `genesisBlockHeader` and `pre` and build the corresponding blockchain in the client. Then the new block, described by its RLP found in the `rlp` object of the test (RLP of a complete block, not the block header only), is read. If the client concludes that the block is valid, it should execute the block and verify the parameters given in `blockHeader` (block header of the new block), `transactions` (transaction list) and `uncleHeaders` (list of uncle headers). If the client concludes that the block is invalid, it should verify that no `blockHeader`, `transactions` or `uncleHeaders` object is present in the test.

### Basic structure

```
{
   "validRLP_test": {
       "genesisBlockHeader": { ... },
       "pre": { ... },
       "rlp": { ... },
       "blockHeader": { ... },
       "transactions": { ... },
       "uncleHeaders": { ... }
   },
   "invalidRLP_test": {
       "genesisBlockHeader": { ... },
       "pre": { ... },
       "rlp": { ... }
   },
   ...
}
```

### Sections

The `genesisBlockHeader` section:
* `coinbase`: The block's coinbase address, to be returned by the `COINBASE` instruction.
* `difficulty`: The block's difficulty, to be returned by the `DIFFICULTY` instruction.
* `gasLimit`: The block's gas limit.
* `number`: The block's number.
* `timestamp`: The block's timestamp.
* `parentHash`: The block's parent hash.
* `bloom`: The block's bloom.
* `extraData`: The block's extraData.
* `gasUsed`: The block's used gas.
* `nonce`: The block's nonce.
* `receiptTrie`: The block's receipt trie.
* `stateRoot`: The block's state root.
* `transactionsTrie`: The block's transactions trie.
* `uncleHash`: The block's hash of the uncle list.

The `pre` section:
as described in State Tests.

The `rlp` section contains the rlp of the new block.

The `blockHeader` section describes the block header of the new block in the same format as described in `genesisBlockHeader`.

The `transactions` section is a list of transactions which have the same format as in Transaction Tests.

The `uncleHeaders` section is a list of blocks which have the same format as descibed in `genesisBlockHeader`.