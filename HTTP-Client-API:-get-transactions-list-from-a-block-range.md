## Description
Provided a block range - return the list of all included transactions. Range can be defined by either 2 block heights or 2 block hashes and there is a maximum lenght of the range (currently - 10 blocks).

## Endpoints
### Get by block heights
```
GET /block/txs/list/height
```
It has the following mandatorary query parameters:
* **from** (*integer*) - the height of the first block to start the range from
* **to** (*integer*) - the height of the last block to end the range to

### Get by block hashes
```
GET /block/txs/list/hash
```
It has the following mandatorary query parameters:
* **from** (*string*) - the hash of the first block to start the range from
* **to** (*string*) - the hash of the last block to end the range to

### Optional params
Both endpoints provide the following optional query parametes:
* **tx_encoding** (`message_pack` or `json`) - how to encode transactions. Options are [MessagePack](https://msgpack.org/) or as a JSON objects. Since MessagePack is more compact it is expected that it would be used for client apps. Default: `message_pack`
* **tx_types** (`spend`, `oracle_query`, etc.) - filter on transaction's type. Use this to get **only** these specified transaction types. If more than one type is specified - the types are comma separated. By default all transaction types are returned.
* **exclude_tx_types** (`spend`, `oracle_query`, etc.) - filter on transaction's type. Use this to get **all but** these specified transaction types. If more than one type is specified - the types are comma separated. By default none transaction types are filtered out.

### Return values
* Code **200** - successful request, response body looks like:
```
{  
   "data_schema":"MsgPackTxs",
   "transactions":[  
      "tx$..."
   ]
}
```
* Code **400** - bad input: either erronous hashes or heights or too big range requested. Usually there is a reason provided in the response body. Example response bodies:

If the `to` points to a block that is mined before the one pointed by `from`
```
{"reason":"From's height is bigger than To's"}
```

If the range requested is too long:
```
{"reason":"Range too big"}
```

If the specified transaction type is invalid:
```
{"reason":"Unknown transaction type"}
```
* Code **404** - at least one of the requested blocks in the range is not found. Example response bodies:

If the requested block is not yet mined:
```
{"reason":"Chain too short"}
```

If the block hash is not found:
```
{"reason":"Block not found"}
```

## Examples

#### Get all transactions between blocks 5 and 10
By height
```
$  curl -G 'http://127.0.0.1:3113/v2/block/txs/list/height' --data-urlencode 'from=5' --data-urlencode 'to=10'
{  
   "data_schema":"MsgPackTxs",
   "transactions":[  
      "tx$...",
      ...
   ]
}
```

By hash (the block hashes provided below are for the example and are not part of the testnet)
```
$ curl -G 'http://127.0.0.1:3113/v2/block/txs/list/hash' --data-urlencode 'from=bh$6E8x2iJnzU2vD8tUmbnRJDhgvWj4dBqaRut5MU4rHttpha37Y' --data-urlencode 'to=bh$Z8hcpPtrYQkPzhuYnC3eiakWyHm5v5FuKs5Ziievy9SPt3Br'
{  
   "data_schema":"MsgPackTxs",
   "transactions":[  
      "tx$...",
      ...
   ]
}
```

#### Get transactions as JSON objects
We need just to add the optional `tx_encoding=json`
```
$ curl -G 'http://127.0.0.1:3113/v2/block/txs/list/height' --data-urlencode 'from=8' --data-urlencode 'to=11' --data-urlencode 'tx_encoding=json'

{  
   "data_schema":"JSONTxs",
   "transactions":[  
      {  
         "block_hash":"bh$43TA3PEJAzSTTxVoL4FgXpKKxeVJJuMY1KymsT5V5QPx9YsFR",
         "block_height":9,
         "signatures":[  
            "sg$24GJCUbFtKg3zLgZGmwtj1SM4JBeHdcuudJnVRLWoaae5MkVnWkqxcAfhfqqDEH4LMNnYQxcwsY33QqcoxZTHsBqnxC6x9ucPPhQdmm"
         ],
         "tx":{  
            "amount":42,
            "data_schema":"SpendTxJSON",
            "fee":2,
            "nonce":2,
            "recipient":"ak$3kj9ijauBtf2SZQdJm1f1",
            "sender":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "type":"spend",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$2TkTmJ3EixNH6E3ojqMAEifF4KSVuwA1GuDbPzqYDc9PvngrN5",
         "block_height":8,
         "signatures":[  
            "sg$24GJCVPdq8iFMWMrpogYzMU2wmzdYh2e8mwupzUqkhba1BfEYhcioya25muiRgF85RLipBuxcfzLJ6MujASe9NoVWdw9fBCRC11iswV"
         ],
         "tx":{  
            "amount":42,
            "data_schema":"SpendTxJSON",
            "fee":2,
            "nonce":1,
            "recipient":"ak$3kj9ijauBtf2SZQdJm1f1",
            "sender":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "type":"spend",
            "vsn":1
         }
      }
   ]
}
```

#### Show only `spend` and `oracle_query` transactions
We need to pass `tx_types=spend,oracle_query` as a query param. No oracle_queries in this example, though
```
$ curl -G 'http://127.0.0.1:3113/v2/block/txs/list/height' --data-urlencode 'from=8' --data-urlencode 'to=11' --data-urlencode 'tx_encoding=json' --data-urlencode 'tx_types=spend,oracle_query'
{  
   "data_schema":"JSONTxs",
   "transactions":[  
      {  
         "block_hash":"bh$43TA3PEJAzSTTxVoL4FgXpKKxeVJJuMY1KymsT5V5QPx9YsFR",
         "block_height":9,
         "signatures":[  
            "sg$24GJCUbFtKg3zLgZGmwtj1SM4JBeHdcuudJnVRLWoaae5MkVnWkqxcAfhfqqDEH4LMNnYQxcwsY33QqcoxZTHsBqnxC6x9ucPPhQdmm"
         ],
         "tx":{  
            "amount":42,
            "data_schema":"SpendTxJSON",
            "fee":2,
            "nonce":2,
            "recipient":"ak$3kj9ijauBtf2SZQdJm1f1",
            "sender":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "type":"spend",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$2TkTmJ3EixNH6E3ojqMAEifF4KSVuwA1GuDbPzqYDc9PvngrN5",
         "block_height":8,
         "signatures":[  
            "sg$24GJCVPdq8iFMWMrpogYzMU2wmzdYh2e8mwupzUqkhba1BfEYhcioya25muiRgF85RLipBuxcfzLJ6MujASe9NoVWdw9fBCRC11iswV"
         ],
         "tx":{  
            "amount":42,
            "data_schema":"SpendTxJSON",
            "fee":2,
            "nonce":1,
            "recipient":"ak$3kj9ijauBtf2SZQdJm1f1",
            "sender":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "type":"spend",
            "vsn":1
         }
      }
   ]
}
```
