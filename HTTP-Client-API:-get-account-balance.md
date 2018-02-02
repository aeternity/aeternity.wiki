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