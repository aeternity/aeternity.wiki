See [issue #3194](https://github.com/aeternity/aeternity/issues/3194).

Currently, the State Channel FSMs stay (mostly) blocked until minimum-depth confirmation after a chain interaction tx (e.g. `create_tx`, `deposit_tx`, `withdraw_tx`), allowing generic messages, but no interactions affecting the offchain state. This can lead to very long delays before the channel becomes usable.

This article explores the possibility of relaxing the minimum-depth restriction. While letting the client start using the channel much earlier, it does introduce a number of new challenges that need to be addressed.

The initial reason for blocking the FSM while waiting for minimum-depth confirmation was to minimize the risk of "time travel", where the underlying assumptions for the interaction - or even the very existence of the channel on-chain - are suddenly reverted. In the case of the `channel_create_tx`, it is obvious that if it is evicted from the chain, the off-chain part of the channel is effectively disconnected from the chain, and no further chain interactions are possible. If e.g. a `channel_deposit_tx` is evicted, off-chain transactions depending on the resulting new account balances may be invalidated.

There are a few different ways to address this problem:
1. Suspend the channel FSMs until a sufficient number of blocks have piled on top of the tx to make an eviction highly unlikely, then treat any eviction event as a fatal error. A drawback is that the client will have to wait, potentially a very long time. This may disqualify state channels for many use cases.
2. Allow the possibility of time travel; save all off-chain states so that it's possible to roll back. Assume this is ok for the client (it likely isn't)
3. Give the client the tools to choose a more optimistic path for specific flows, accepting that certain error situations may prove fatal.

For now, we will focus on option 3. The second option could perhaps be said to be covered by the published State Channel protocol and channel API (basically, you can already write your own client-side FSM, completely bypassing the built-in FSM).

## Intermediate solutions

### Setting `minimum_depth` to zero

### Modifiable `minimum_depth` per transaction

### Modifiable `minimum_depth` default

### Asking the FSM to quit waiting for confirmation
