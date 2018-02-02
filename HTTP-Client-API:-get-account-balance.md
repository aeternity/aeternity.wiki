## Description
Provided an account's public key, fetch its balance. Optionally provide a block reference (hash or height) to get the balance at that point of time.

## Endpoints
### Get account balance
```
GET /account/balance/{account_public_key}
```
It has no mandatorary query parameters.

### Optional params
The endpoint supports the following optional query parametes:
* **height** (*integer*) - a block's height to get balance at.
* **hash** (*string*) - a block's hash to get balance at.

### Return values
* Code **200** - successfull request, response body looks like:
```
{"balance":14340}
```
* Code **400** - bad input
If the hash provided as an account public key is not actually a valid public key hash:
```
{"reason":"Invalid account hash"}
```
If the hash provided as a block's hash is not actually a valid block hash:
```
{"reason":"Invalid block hash"}
```
If both hash and height are provided but the hash of the block with that height is different than the hash provided:
```
{"reason":"Invalid height and hash combination"}
```

* Code **400** - not found-s. Either the block requested or the account was not found.
If the block requested was not found
```
{"reason":"Block not found"}
```
If the account was not found (note accound could have not been created yet):
```
{"reason":"Account not found"}
```
## Examples
Examples below are run on a node with a client API served on port `3113`.

#### Get account balance at top
```
$ curl -G 'http://127.0.0.1:3113/v2/account/balance/ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg'
{"balance":14340}
```


#### Get at height 30
```
$ curl -G 'http://127.0.0.1:3113/v2/account/balance/ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg' --data-urlencode 'height=30'
{"balance":300}
```


#### Get at height 30 by hash
Hash of block with height 30 is `bh$2Yrk91ysDS8X4FgULJi3z8RKCaVPV1KUX73iBLXkGooXugY3L1`
```
$ curl -G 'http://127.0.0.1:3113/v2/account/balance/ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg' --data-urlencode 'hash=bh$2Yrk91ysDS8X4FgULJi3z8RKCaVPV1KUX73iBLXkGooXugY3L1'
{"balance":300}
```


#### Get at height 30 by hash and height
Hash of block with height 30 is `bh$2Yrk91ysDS8X4FgULJi3z8RKCaVPV1KUX73iBLXkGooXugY3L1`
```
$ curl -G 'http://127.0.0.1:3113/v2/account/balance/ak$3du5GfVu6VbDaK2VPH99pcVXaf5rUudNjuDKay44D3MaVCmNhf6oARkdmS2jnmuzkf69BUDTLzdeqNjMo3KgNmDB9Ssxwg' --data-urlencode 'hash=bh$2Yrk91ysDS8X4FgULJi3z8RKCaVPV1KUX73iBLXkGooXugY3L1'  --data-urlencode 'height=30'
{"balance":300}
```