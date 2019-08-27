# Design

The design can be found in the [protocol repository][protocol_repo].

[protocol_repo]: https://github.com/aeternity/protocol/tree/master/channels

# Implementation

NOTE: These notes concern the `Erlang` implementation of state channel which is part of the [aeternity node][aeternity_repo].

[aeternity_repo]: https://github.com/aeternity/aeternity

## FSM

[aesc_fsm.erl][aesc_fsm] implements the following logic:

![](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/aeternity/aeternity/master/docs/state-channels/fsm.puml&fmt=svg)

[**Download Image**](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/aeternity/aeternity/master/docs/state-channels/fsm.puml&fmt=svg)

**NOTE:** If you believe the image is outdated you might have to purge the Github cache by running `curl -X PURGE https://camo.githubusercontent.com/SOMELONGID`. You can get the link by right-clicking the preview image and copying the image address.

[aesc_fsm]: https://github.com/aeternity/aeternity/blob/master/apps/aechannel/src/aesc_fsm.erl

# Progress Reports

[Late August 2019](https://forum.aeternity.com/t/state-channels-bi-weekly-development-update-late-august-2019/4445)

[Early August 2019](https://forum.aeternity.com/t/state-channels-bi-weekly-development-update-early-august-2019/4280)

# Reading Material

[Miller, Andrew, et al. "Sprites and State Channels: Payment Networks that Go Faster than Lightning."](https://arxiv.org/abs/1702.05812v2)

[Malavolta, Giulio, et al. "Concurrency and privacy with payment-channel networks." Proceedings of the 2017 ACM SIGSAC Conference on Computer and Communications Security. ACM, 2017.](https://eprint.iacr.org/2017/820.pdf)

[Dziembowski, Stefan, et al. PERUN: Virtual Payment Channels over Cryptographic Currencies⋆. IACR Cryptology ePrint Archive, 2017: 635, 2017.](https://eprint.iacr.org/2017/635/20180303:184704)

[Roos, Stefanie, et al. "Settling Payments Fast and Private: Efficient Decentralized Routing for Path-Based Transactions." arXiv preprint arXiv:1709.05748 (2017).](https://arxiv.org/abs/1709.05748v2)

[Tremback, Jehan, and Zack Hess. "Universal payment channels."
(2015).](https://althea.net/documents/universal-payment-channels.pdf)

