### List of transactions

* [Coinbase](Coinbase-Transaction)

https://github.com/aeternity/epoch/wiki/Transaction

### Common transaction data

| Field | Type | Description |
| :---: | --- | --- | 
| `nonce` | `u64` | Ever-increasing counter meant to make a transaction unique |

### Signed transaction envelope

| Field | Type | Description |
| :---: | --- | --- | 
| `data` | `[u8]` | Binary transaction data |
| `signatures` | `[[u8]]` | List of transaction signatures |
