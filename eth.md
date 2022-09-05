# eth namespace
Additions to the eth namespace include functions to query the node for more information, and better understand the blockchain state. 

## eth_callBundle
(TODO)

## eth_getCompactBlock
Requests the node to fetch a block, but discarding most of the data of the block and only returning some details of the block

**Parameters**

0. `Quantity | Tag | Hash` The block to fetch
1. `Boolean` Return block logs

**Returns**

`Object` The fetched block's data, or `null` if the block was not found

- `number` The number of the fetched block
- `hash` The hash of the fetched block
- `parentHash` The block's parent hash
- `logs` If requested, an `Array` of compact logs, containing the `address, data, topics` fields of the log emitted. Otherwise `null`

(TODO: examples)

## eth_multicall
(TODO)
