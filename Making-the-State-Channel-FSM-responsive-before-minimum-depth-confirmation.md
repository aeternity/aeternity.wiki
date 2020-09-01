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

It is already possible to configure the `minimum_depth` setting, and with `minimum_depth: 0`, the channel will become usable as soon as the tx is spotted on-chain (so-called microblock confirmation). However, this means that all subsequent on-chain interactions will be treated the same way, and there will always be a risk that an on-chain update is evicted and essentially reverted. Essentially, this becomes similar to option 2 above: allowing the possibility of time-travel.

### Modifiable `minimum_depth` per transaction

One could imagine setting the default `minimum_depth` value to something low, allowing the channel to get started quickly, then passing a specific `minimum_depth` for each on-chain interaction that needs more conservative confirmation.

There is some built-in support for this already, via the `minimum_depth_strategy` option (only currently supported option: `txfee`).
This feature hasn't been officially documented, but works like this:

If `minimum_depth_strategy: txfee` is given as an initial channel option, the `minimum_depth: MinDepthFactor` value will be interpreted as follows:

* If 0 (zero), all on-chain interactions will have `minimum_depth == 1`
* If >0, `minimum_depth = ceil( math:pow( (TxFee/MinimumGasPrice), 1/MinDepthFactor ))`

As an example, assuming the default `MinimumGasPrice == 1 000 000 000`

**With Factor == 1**
|            Fee| Min-depth
|---------------| ---------
|     1000000000| 1
|     1500000000| 2
|     2000000000| 2
|     3000000000| 3


**With Factor == 2**
|            Fee| Min-depth
|---------------| ---------
|     1000000000| 1
|     6000000000| 3
|     9000000000| 3
|    30000000000| 6

**With Factor == 3**
|            Fee| Min-depth
|---------------| ---------
|     1000000000| 1
|     6000000000| 2
|     9000000000| 3
|    30000000000| 4

This would make it possible to adjust minimum-depth confirmation with the transaction fee. While not exactly addressing the problem under consideration, it does offer a bit more flexibility than the documented support (and yes, this feature will be documented).

### Modifiable `minimum_depth` default

There is something to be said for being able to start out with a low value for `minimum_depth` and then increase it as the "investment" in the session grows. This could be done on a per-client basis by adding a request in the WebSocket API. This would modify the `minimum_depth` default locally, and should be coordinated e.g. via generic messages, so that both peers do it. Strictly speaking, the `minimum_depth` value doesn't have to be the same on both sides, but the most conservative side 'wins', since both FSMs wait for the peer to receive confirmation.

[Issue](https://github.com/aeternity/aeternity/issues/3342)

### Asking the FSM to quit waiting for confirmation

Another idea is to allow the client to request the FSM to stop waiting for minimum-depth confirmation and get ready to process requests. The FSM should report on the minimum-depth confirmation once it arrives. As above, for this to be useful, both clients would need to do it, e.g. coordinated via generic messages. Otherwise, one FSM will remain blocked waiting for confirmation, and will not respond to any attempted on- or off-chain transactions.

In this case, the client would accept the consequences should e.g. a deposit/withdrawal be evicted and the on-chain state revert back to the previous balances. In this case, the FSMs, as currently implemented, would not be able to proceed - at least not to eventually close, since the off-chain balances do not match the on-chain ones. Clients _could_ prepare for this by keeping an off-chain state from before the deposit/withdrawal, then leaving and reestablishing with the saved state.

[Issue](https://github.com/aeternity/aeternity/issues/3343)

## Timers for State Channel FSMs

The current FSM implementation uses `gen_statem` timers for different states. There are issues with this, especially as the implementation has evolved to become at least somewhat responsive in each state (generic messages are basically always allowed). In the current FSM implementation, each time an event is handled, the inactivity timer is reset. The timer support in `gen_statem` is actually quite advanced, and it's possible to set multiple concurrent named timers, which are only canceled explicitly. This could be one way of keeping track of "background waits", such as a minimum depth confirmation.

### The notion of time in State Channel sessions

A problem with using millisecond timers for minimum depth confirmation is that the blockchain progression is only loosely coupled to time. For example, even microblock confirmations may in rare cases take several minutes to arrive, e.g. if miners ignore the tx due to a large number of more profitable txs, or (perhaps more likely) that a leader is elected which doesn't produce any microblocks, leading to an empty generation.

It might be more practical to be able to order inactivity timers from the chain watcher. For example, a timer could fire if an expected tx type does not appear on-chain within X number of keyblocks and/or Y number of microblocks. The FSM could use such timers internally, or they could be ordered by the client, via the FSM.

[Issue](https://github.com/aeternity/aeternity/issues/3344)