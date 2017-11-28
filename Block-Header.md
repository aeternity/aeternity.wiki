# Structure

| Field | Type | Description |
| :---: | --- | --- | 
| `version` | `u64` | Software version |
| `height` | `u64` | Number of the block at the top of the strongest chain |
| `prev_hash` | `[u8; 32]` | The hash of the previous block in the chain |
| `txs_hash` | `[u8; 32]` | Root hash of the Merkle tree of transactions in the block |
| `state_hash` | `[u8; 32]` | Root hash of the Merkle tree of account balances in the block |
| `target` | `u64` | Threshold below which the hash of the Cuckoo Cycle PoW solution must be |
| [`pow`](https://github.com/aeternity/epoch/wiki/Proof-of-Work) | `[u32; 42]` | Cuckoo Cycle PoW solution | 
| [`nonce`](https://github.com/aeternity/epoch/wiki/Proof-of-Work) | `u64` | Used as proof of work |
| `time` | `u64` | Block creation time, milliseconds since Epoch |

Numbers used as big-endian.