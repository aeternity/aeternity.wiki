# Header fields

| Field | Type | Description |
| :---: | --- | --- | 
| `version` | `u64` | Software version |
| `height` | `u64` | Number of the block at the top of the strongest chain |
| `prev_hash` | `[u8; 32]` | The hash of the previous block in the chain |
| `root_hash` | `[u8; 32]` | Root hash of the Merkle tree of transactions in the block |
| `difficulty` | `u32` | The difficulty of this block |
| `nonce` | `u64` | Used as proof of work |
| `time` | `u64` | Block time |
