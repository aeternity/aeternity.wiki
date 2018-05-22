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
* **tx_types** (`coinbase`, `spend`, `oracle_query`, etc.) - filter on transaction's type. Use this to get **only** these specified transaction types. If more than one type is specified - the types are comma separated. By default all transaction types are returned.
* **exclude_tx_types** (`coinbase`, `spend`, `oracle_query`, etc.) - filter on transaction's type. Use this to get **all but** these specified transaction types. If more than one type is specified - the types are comma separated. By default none transaction types are filtered out.

### Return values
* Code **200** - successful request, response body looks like:
```
{  
   "data_schema":"MsgPackTxs",
   "transactions":[  
      "tx$CETq3Y5E6Ga91d7VwHmBMhfBYhDNBte2YsknHCQURd8tznbiqq8s8KekPQQ7jdFVcW1D3Jrv4o92zBXs2JkXu5bdFipEAmXozbsagcCCRPmMSbc2NbkWLve9PNeTxNsMwzKSdQ5MbpZWsKW2EUoMercMUJmkWrPhdxXYQQ52qkQ5xcGGM7pWsnC47ueRx4LVnJqq4ApxxaVZvPxNJuxMBnbBE78oRj9q3B4FT9kHRNJpVUBn2J5wJpZG4XLn3YhWoQKTPWuzczT9vLM3u5fe99QHnNuKEGr53TMJNPgzZYyWEi6vRFSP1veztEKYY1z5qYEs91pvmkK9x75UngQXUeXdqvQR2CRw5sCKLxUxm1iM4AGjz"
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
Examples below are run on a node with a client API served on port `3113`.

#### Get all transactions between blocks 5 and 10
By height
```
$  curl -G 'http://127.0.0.1:3113/v2/block/txs/list/height' --data-urlencode 'from=5' --data-urlencode 'to=10'
{  
   "data_schema":"MsgPackTxs",
   "transactions":[  
      "tx$CETq3Y5E6Ga91d7VwHmBMhfBYhDNBte2YsknHCQURd8tznbiqq8s8KekPQQ7jdFVcW1D3Jrv4o92zBXs2JkXu5bdFipEAmXozbsagcCCRPmMSbc2NbkWLve9PNeTxNsMwzKSdQ5MbpZWsKW2EUoMercMUhwYBEnWwUGYaM5cqphUxrbsa6da329xiUJgeg5BbUoPWabFacCaVCQnFzLEwNcKh6YwPgYrZx8z1CLCoCX2vgdFBSwDaxpFvsbQEts8ut15vaZdhenbuwWD3MskdtdoXgAt5UfNjUKhkrCRfFw71sxgC4tCgCFdFSewNWar83j4uUkatDMTkUzfZBeDDmeto9crDgzqB4eFfKEQsFmBdsdnG",
      "tx$CETq3Y5E6Ga91d7VwHmBMhfBYhDNBte2YsknHCQURd8tznbiqq8s8KekPQQ7jdFVcW1D3Jrv4o92zBXs2JkXu5bdFipEAmXozbsagcCCRPmMSbc2NbkWLve9PNeTxNsMwzKSdQ5MbpZWsKW2EUoMercMUJmkWrNaHeZTQADGcoSxVhg8pE69mazioYrTeQ9DoRyXjpCwEZoPXe5UASG2vEougLvWecyNNr7zJ7kZqVyDzfDxZuvv69YMMdAvzsg1RdM4RaCkWQY7Ae1Mr3BvZn2spoqFiGbA4FJyhjXk4KoZZyrTJKf8E9FMCiMei162c3uzqS9Em6dUS17PxaXqMqfU84zB4TV1pmLzyaKm15F9kfcFo",
      "tx$3hNmVXAigCH8pNRLLXKuYNdqei8hWqzfvuigHPu9LBsbhVbC2APDrzMg8Wbt9H6Y9ddbV3ihE6KLBrQPAbj48rfftpgnpMz9eRD2Cjy8Yr9dGud6dvE7SU6KueNhX1MEWKLscVJ3uG4wD9uWEMYnL1GqmYuS8wjyjqEEdkUVMQaKGELMYNKnPzvQBaMUhEGY3GFk4eXqjEnVfbefTtopcgiq3DZsnvXWKmJR6podBf2qFvDJbX1D6952VPMK2CFD6ZDHPWCKKJcpoBaJLRcZvckNJw3uWSuPbe9UW8XvFjZNr3uyBmao6itA3iTAExhEyTNc1JxTugFzdHDrEZupFDQMATd1VsHnuX3oJFyVUtWVgD3yFSLHUomzWEWpGABY7TYjJfZjapw59pnNLuebdxiqPbBGTZuQfEn5LeCV4F9f2Avjw4wVvwM",
      "tx$HepiMyXznU4qRJAwyF9AwV2CLNA2E4VKfFuNNpDgzSpLRRgZwz3jJm4xMKJ1mXqwseHU6GqVYeCTqsx3GDjrQpTHPLgsKhn9oTJVZ8EY7CM3EgoSobcLo2HmTmqF1SpsKcBkTP1wPS76rU1tnMLQ99b8WBR6CdG25BCLS9QXmGG8frYV1SbNQYcPzUN4prHAV7QitYDgBBjctmPeZBg25uj5JHbZdEjzhEmXxV3YF5Zcmv2S51N2JqRjeDR45DxNssi5D3hcG26fFMM5mVTsqgRJWiiGfF3GpHbE4XAvkJFnYtUPmtFkx2JyvEpqqA4wug5RBC3Xm7NpTbnfsvTMJTwKuXbgHUAjNFEHfJW2hCaigKfVncgEs",
      "tx$CuD5Nt9twznDW5YQMArSuUVbjSYypjFYpwgxPN59mgzL9jBue8R5meAFi9exjY3SV6gXCo12YnTugu4CqNGcqgDgfjUdE3dFA9r4JpekKZw57DGKswvsRQaWTMxmqSYJcPxiPdtFofWNGeJk1whH4tCvFdpRx4chS3sRBCtL9543cDrRfT7uNWehKgDPEZZZzzL556f85RqoXMwEmhffAWKd2avx6swGFcg8pUjQyUB9EQB4uyBzAbkaqm1F7SpMzsyUMsQLTSDbJQ1Ttk29GbR3sF84KrNaFsQywyWL8oP8CocQhPYgfHxiCU9vCZWvyszfKBUKvKKXwtBCvMRuxPaxQpvKmneU14rUKpn3mt1MUVjhqi5KFXBccvDnyEvjuUMHZZAXXJ54xDzUrvuGEaJttWRfQ7bLUy2msJFJj2Ls613EFkW91DJB",
      "tx$HepiMyXznU4qRJAwyF9AwV2CLNA2E4VKfFuNNpDgzSpLRRgZwz3jJm4xMKJ1mXqwseHU6GqVYeCTqsx3GDjrQpTHPLgsKhn9oTJVZ8EY7CM3EgoSobcLo2HmTmqF1SpsKcBkTP1wPS76rU1tnMLQ99b8WBR6CdG2FVVB1pvND5Rm7PmCSknAmzYvVA4vLyZg5JPWBfaG6Qx4pWQU2PGhFNZcX2M6cHciLepkxQRpkzDRZjKHjTfxrMYTX8pDewXi9qKV7aRcYfgidSc33KMoGhVVDGtguCGzGxknYwRY7LwJnRQHJLXJng2wGnBp7p1exW8FjUuNCYW7fjYZhsENGuaWDMzACRHpp4S4EhByvSeD4oPQN8ggx",
      "tx$raRR4C9enFjGMkPgicyziNTXYtVaX4vRqh2ErVLc3gVrW4GFgXTiFKKcVtH2j8zyHh1v9BqKDkeTmPVDnmM9NsHq1yZT87YzREvFfpLRQfUmDyjb4LP2Wwkx1kYMyRXHThzQ7erDvgvWq6f6SVhcA5y3PHhicC2kzgHs5WpQF1t6hpumqD96tQRBsLkWXTJRT1TBZSyNU1bVaVFpDtoQKzU4bHirqZ4QcMygYaxDfaA5BnBZUXJBx5RZZWiGd4ikAzXoBnzyTBToKuRhMX531LkmNyXPNTgUpkywAeY7FFBwopcPVJr6GQh44QRk1Tgkrc3BxLvVLuyL9qFWztrSMJYoy5dTzwjnnaRH7dkdMJYS3mC8zM",
      "tx$raRR4C9enFjGMkPgicyziNTXYtVaX4vRqh2ErVLc3gVrW4GFgXTiFKKcVtH2j8zyHh1v9BqKDkeTmPVDnmM9NsHq1yZT87YzREvFfpLRQfUmDyjb4LP2Wwkx1kYMyRXHThzQ7erDvgvWq6f6SVhcA5y3PHhicBoSadDnZtcCVczMh8DcjptL9ZpGJhy12ybHmxMYd79urv4KzqQqA1SYwAe95aahnEwXNJo3heWDn2NHbX6aTBX4HKxTn3DYnuZteip9Rbo6rJXUjTxzKnf2HfbQoxkCXoKULzjXY4teafu3Pj75YkC5wBs15YsvNDPukwxffg29vBqFLKNVXFebfP4kXzaSLuKNBH2hj1iXS9VtLpr2gS"
   ]
}
```

By hash (the block hashes provided below are for the example and are not part of the testnet)
```
$ curl -G 'http://127.0.0.1:3113/v2/block/txs/list/hash' --data-urlencode 'from=bh$6E8x2iJnzU2vD8tUmbnRJDhgvWj4dBqaRut5MU4rHttpha37Y' --data-urlencode 'to=bh$Z8hcpPtrYQkPzhuYnC3eiakWyHm5v5FuKs5Ziievy9SPt3Br'
{  
   "data_schema":"MsgPackTxs",
   "transactions":[  
      "tx$CETq3Y5E6Ga91d7VwHmBMhfBYhDNBte2YsknHCQURd8tznbiqq8s8KekPQQ7jdFVcW1D3Jrv4o92zBXs2JkXu5bdFipEAmXozbsagcCCRPmMSbc2NbkWLve9PNeTxNsMwzKSdQ5MbpZWsKW2EUoMercMUhwYBEnWwUGYaM5cqphUxrbsa6da329xiUJgeg5BbUoPWabFacCaVCQnFzLEwNcKh6YwPgYrZx8z1CLCoCX2vgdFBSwDaxpFvsbQEts8ut15vaZdhenbuwWD3MskdtdoXgAt5UfNjUKhkrCRfFw71sxgC4tCgCFdFSewNWar83j4uUkatDMTkUzfZBeDDmeto9crDgzqB4eFfKEQsFmBdsdnG",
      "tx$CETq3Y5E6Ga91d7VwHmBMhfBYhDNBte2YsknHCQURd8tznbiqq8s8KekPQQ7jdFVcW1D3Jrv4o92zBXs2JkXu5bdFipEAmXozbsagcCCRPmMSbc2NbkWLve9PNeTxNsMwzKSdQ5MbpZWsKW2EUoMercMUJmkWrNaHeZTQADGcoSxVhg8pE69mazioYrTeQ9DoRyXjpCwEZoPXe5UASG2vEougLvWecyNNr7zJ7kZqVyDzfDxZuvv69YMMdAvzsg1RdM4RaCkWQY7Ae1Mr3BvZn2spoqFiGbA4FJyhjXk4KoZZyrTJKf8E9FMCiMei162c3uzqS9Em6dUS17PxaXqMqfU84zB4TV1pmLzyaKm15F9kfcFo",
      "tx$3hNmVXAigCH8pNRLLXKuYNdqei8hWqzfvuigHPu9LBsbhVbC2APDrzMg8Wbt9H6Y9ddbV3ihE6KLBrQPAbj48rfftpgnpMz9eRD2Cjy8Yr9dGud6dvE7SU6KueNhX1MEWKLscVJ3uG4wD9uWEMYnL1GqmYuS8wjyjqEEdkUVMQaKGELMYNKnPzvQBaMUhEGY3GFk4eXqjEnVfbefTtopcgiq3DZsnvXWKmJR6podBf2qFvDJbX1D6952VPMK2CFD6ZDHPWCKKJcpoBaJLRcZvckNJw3uWSuPbe9UW8XvFjZNr3uyBmao6itA3iTAExhEyTNc1JxTugFzdHDrEZupFDQMATd1VsHnuX3oJFyVUtWVgD3yFSLHUomzWEWpGABY7TYjJfZjapw59pnNLuebdxiqPbBGTZuQfEn5LeCV4F9f2Avjw4wVvwM",
      "tx$HepiMyXznU4qRJAwyF9AwV2CLNA2E4VKfFuNNpDgzSpLRRgZwz3jJm4xMKJ1mXqwseHU6GqVYeCTqsx3GDjrQpTHPLgsKhn9oTJVZ8EY7CM3EgoSobcLo2HmTmqF1SpsKcBkTP1wPS76rU1tnMLQ99b8WBR6CdG25BCLS9QXmGG8frYV1SbNQYcPzUN4prHAV7QitYDgBBjctmPeZBg25uj5JHbZdEjzhEmXxV3YF5Zcmv2S51N2JqRjeDR45DxNssi5D3hcG26fFMM5mVTsqgRJWiiGfF3GpHbE4XAvkJFnYtUPmtFkx2JyvEpqqA4wug5RBC3Xm7NpTbnfsvTMJTwKuXbgHUAjNFEHfJW2hCaigKfVncgEs",
      "tx$CuD5Nt9twznDW5YQMArSuUVbjSYypjFYpwgxPN59mgzL9jBue8R5meAFi9exjY3SV6gXCo12YnTugu4CqNGcqgDgfjUdE3dFA9r4JpekKZw57DGKswvsRQaWTMxmqSYJcPxiPdtFofWNGeJk1whH4tCvFdpRx4chS3sRBCtL9543cDrRfT7uNWehKgDPEZZZzzL556f85RqoXMwEmhffAWKd2avx6swGFcg8pUjQyUB9EQB4uyBzAbkaqm1F7SpMzsyUMsQLTSDbJQ1Ttk29GbR3sF84KrNaFsQywyWL8oP8CocQhPYgfHxiCU9vCZWvyszfKBUKvKKXwtBCvMRuxPaxQpvKmneU14rUKpn3mt1MUVjhqi5KFXBccvDnyEvjuUMHZZAXXJ54xDzUrvuGEaJttWRfQ7bLUy2msJFJj2Ls613EFkW91DJB",
      "tx$HepiMyXznU4qRJAwyF9AwV2CLNA2E4VKfFuNNpDgzSpLRRgZwz3jJm4xMKJ1mXqwseHU6GqVYeCTqsx3GDjrQpTHPLgsKhn9oTJVZ8EY7CM3EgoSobcLo2HmTmqF1SpsKcBkTP1wPS76rU1tnMLQ99b8WBR6CdG2FVVB1pvND5Rm7PmCSknAmzYvVA4vLyZg5JPWBfaG6Qx4pWQU2PGhFNZcX2M6cHciLepkxQRpkzDRZjKHjTfxrMYTX8pDewXi9qKV7aRcYfgidSc33KMoGhVVDGtguCGzGxknYwRY7LwJnRQHJLXJng2wGnBp7p1exW8FjUuNCYW7fjYZhsENGuaWDMzACRHpp4S4EhByvSeD4oPQN8ggx",
      "tx$raRR4C9enFjGMkPgicyziNTXYtVaX4vRqh2ErVLc3gVrW4GFgXTiFKKcVtH2j8zyHh1v9BqKDkeTmPVDnmM9NsHq1yZT87YzREvFfpLRQfUmDyjb4LP2Wwkx1kYMyRXHThzQ7erDvgvWq6f6SVhcA5y3PHhicC2kzgHs5WpQF1t6hpumqD96tQRBsLkWXTJRT1TBZSyNU1bVaVFpDtoQKzU4bHirqZ4QcMygYaxDfaA5BnBZUXJBx5RZZWiGd4ikAzXoBnzyTBToKuRhMX531LkmNyXPNTgUpkywAeY7FFBwopcPVJr6GQh44QRk1Tgkrc3BxLvVLuyL9qFWztrSMJYoy5dTzwjnnaRH7dkdMJYS3mC8zM",
      "tx$raRR4C9enFjGMkPgicyziNTXYtVaX4vRqh2ErVLc3gVrW4GFgXTiFKKcVtH2j8zyHh1v9BqKDkeTmPVDnmM9NsHq1yZT87YzREvFfpLRQfUmDyjb4LP2Wwkx1kYMyRXHThzQ7erDvgvWq6f6SVhcA5y3PHhicBoSadDnZtcCVczMh8DcjptL9ZpGJhy12ybHmxMYd79urv4KzqQqA1SYwAe95aahnEwXNJo3heWDn2NHbX6aTBX4HKxTn3DYnuZteip9Rbo6rJXUjTxzKnf2HfbQoxkCXoKULzjXY4teafu3Pj75YkC5wBs15YsvNDPukwxffg29vBqFLKNVXFebfP4kXzaSLuKNBH2hj1iXS9VtLpr2gS"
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
         "block_hash":"bh$2WV8VgBWJAF7Y4irLwDYyXhXdMq9ZQo9rkiWhB6axeuAGfA52v",
         "block_height":11,
         "signatures":[  
            "sg$EsykzGM58zPv9sFxLBpivMSBLKCYSkyKLN1xx5sHmASGKQ8WTRmedifbRrkZy43ygBZMikN5QujdEY58MCTKuoqN2x9mkQG9hU8dp"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$Z8hcpPtrYQkPzhuYnC3eiakWyHm5v5FuKs5Ziievy9SPt3Br",
         "block_height":10,
         "signatures":[  
            "sg$24GJCUo7FMcFzgFT7Z8gp28j4zTaqebKbd7WzWvrvjXE8KqYmpMPjBLEm7boYG4j5yRmDJZFipw5K34rZNtwXRTDR4rse49ekmCLojt"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$43TA3PEJAzSTTxVoL4FgXpKKxeVJJuMY1KymsT5V5QPx9YsFR",
         "block_height":9,
         "signatures":[  
            "sg$EsykzE3b6dSBt8QskXmpWV89Nxd6gFmU4munD3axV4Q1viH6DpfvHmDHzywxWYmJhe9aFTNhp76E9thRfQd7Ube278inWKyvv5A2v"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
            "vsn":1
         }
      },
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
            "sg$5fRnXJULv74LZpusMLTgXRVXgKDuUNqKrD3aWhTKLL4qB9cXWUTUPKgxzSGhxAsK3tba38Wg3Z5mCq3HQn8F2bUdqDG1RWESeehaUVmw"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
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

#### Show just `coinbase` transactions
We need just to pass the optional param `tx_types=coinbase`
```
$ curl -G 'http://127.0.0.1:3113/v2/block/txs/list/height' --data-urlencode 'from=8' --data-urlencode 'to=11' --data-urlencode 'tx_encoding=json' --data-urlencode 'tx_types=coinbase'
{  
   "data_schema":"JSONTxs",
   "transactions":[  
      {  
         "block_hash":"bh$2WV8VgBWJAF7Y4irLwDYyXhXdMq9ZQo9rkiWhB6axeuAGfA52v",
         "block_height":11,
         "signatures":[  
            "sg$EsykzGM58zPv9sFxLBpivMSBLKCYSkyKLN1xx5sHmASGKQ8WTRmedifbRrkZy43ygBZMikN5QujdEY58MCTKuoqN2x9mkQG9hU8dp"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$Z8hcpPtrYQkPzhuYnC3eiakWyHm5v5FuKs5Ziievy9SPt3Br",
         "block_height":10,
         "signatures":[  
            "sg$24GJCUo7FMcFzgFT7Z8gp28j4zTaqebKbd7WzWvrvjXE8KqYmpMPjBLEm7boYG4j5yRmDJZFipw5K34rZNtwXRTDR4rse49ekmCLojt"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$43TA3PEJAzSTTxVoL4FgXpKKxeVJJuMY1KymsT5V5QPx9YsFR",
         "block_height":9,
         "signatures":[  
            "sg$EsykzE3b6dSBt8QskXmpWV89Nxd6gFmU4munD3axV4Q1viH6DpfvHmDHzywxWYmJhe9aFTNhp76E9thRfQd7Ube278inWKyvv5A2v"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
            "vsn":1
         }
      },
      {  
         "block_hash":"bh$2TkTmJ3EixNH6E3ojqMAEifF4KSVuwA1GuDbPzqYDc9PvngrN5",
         "block_height":8,
         "signatures":[  
            "sg$5fRnXJULv74LZpusMLTgXRVXgKDuUNqKrD3aWhTKLL4qB9cXWUTUPKgxzSGhxAsK3tba38Wg3Z5mCq3HQn8F2bUdqDG1RWESeehaUVmw"
         ],
         "tx":{  
            "account":"ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg",
            "data_schema":"CoinbaseTxJSON",
            "type":"coinbase",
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

#### Exclude `coinbase` transactions
We need to pass `exclude_tx_types=coinbase` a query parameter.
```
$ curl -G 'http://127.0.0.1:3113/v2/block/txs/list/height' --data-urlencode 'from=8' --data-urlencode 'to=11' --data-urlencode 'tx_encoding=json' --data-urlencode 'exclude_tx_types=coinbase'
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