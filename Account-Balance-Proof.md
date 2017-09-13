# Why

- We store account balances keyed by public key.
- We want to verify account balances when processing transactions in each block.
- We don't want to process each block since inception to calculate up-to-date account balances.
- We want light nodes to verify transactions without access to the rest of the blockchain.

# How

We will store in the header of the block the root of

- the transaction Merkle tree,
- the account balance Merkle tree, 
  - before the application of transactions 
  - and after
- the root of the Merkle tree of the proofs in this block.

We will store proofs in the block itself.

A proof is the hash path up to the root of the Merkle tree, together with the account balance.

# Rolling back on a stronger chain

Suppose we are 2 blocks down a chain and about to switch to a chain that's 3 blocks longer and stronger. We just discard our 
2 blocks and switch to the stronger chain. We don't need to recalculate the account balances as they can be updated from the proofs in the 3 new blocks of the stronger chain.