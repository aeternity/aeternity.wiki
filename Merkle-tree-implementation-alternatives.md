The following evaluates available Merkle tree implementations.

## Table of Contents

* [Open questions](#open-questions)
* [Technical requirements for Merkle tree implementations in
  Aeternity](#technical-requirements-for-merkle-tree-implementations-in-aeternity)
* [Summary of the available Merkle tree
  implementations](#summary-of-the-available-merkle-tree-implementations)
* [Next steps](#next-steps)
* [Context](#context)
  * [Definition of data structures related to Merkle
    trees](#definition-of-data-structures-related-to-merkle-trees)
  * [Merkle trees in blockchains](#merkle-trees-in-blockchains)
    * [Bitcoin](#bitcoin)
    * [Ethereum](#ethereum)
* [Evaluated libraries](#evaluated-libraries)
  * [Merkle tree implementations](#merkle-tree-implementations)
  * [Ethereum's RLP encoding
    implementations](#ethereums-rlp-encoding-implementations)

## Open questions

Confirm that the ability to produce proof of *absence* is a requirement for the Merkle tree in Aeternity.

Confirm that the possibility to store in the Merkle tree for each key in the value a portion that does not affect the hash is beneficial - see 3rd argument of `trie:put/5` (`Meta`) in aeternity/testnet for trees accounts (for [bets and shares](https://github.com/aeternity/testnet/blob/b53f5e1788a3c18651aab7acaa309eebd8929279/apps/ae_core/src/consensus/trees/accounts.erl#L88-L90)), channels (for [shares](https://github.com/aeternity/testnet/blob/b53f5e1788a3c18651aab7acaa309eebd8929279/apps/ae_core/src/consensus/trees/channels.erl#L178-L179)), oracles (for [orders](https://github.com/aeternity/testnet/blob/b53f5e1788a3c18651aab7acaa309eebd8929279/apps/ae_core/src/consensus/trees/oracles.erl#L143-L144)).  If beneficial, it would be a nice-to-have requirement on the Merkle tree implementation - nice-to-have as Merkle tree library could be (1) integrated with auxiliary storage, or (2) amended.

## Technical requirements for Merkle tree implementations in Aeternity

The following identifies the technical requirements on Merkle tree
implementations, distinguishing them in those required for production
and those nice to have in an optimal implementation.

### Requirements for production environment

* Merkle tree able to store, lookup;

* Merkle tree able to compute root hash predictably by performing
  updates in a *specific* order;
  * This is useful for block header preparation and block header
    verification.

* Merkle tree with documented internal structure - so that root hash
  can be reproduced by distinct implementation by application of
  updates in same order;
  * This is useful for block header verification.

* Merkle tree able to return proof of existence in a verifiable
  format;
  * TO-BE-CONFIRMED as required for production rather than optimal solution, depending on open question of proof of absence.

* Merkle tree able to produce "proof of absence" for a key, i.e. a
  proof that no value exists in the tree for the key;
  * Proof of absence would be useful for enabling (alongside proof of
    existence) validation of block having only the headers (i.e. not
    requiring the previous block) in case in the block there are
    transactions that need to assert that the state at the previous
    block was empty for a certain key e.g. [transaction
    `oracle_new_tx` creating a new oracle, whose id cannot be
    reused](https://github.com/aeternity/testnet/blob/b53f5e1788a3c18651aab7acaa309eebd8929279/apps/ae_core/src/consensus/txs/oracle_new_tx.erl#L130);
  * Merkle trees in general are not able to produce proof of absence,
    because the position of an element in the tree is not known - see
    [here](https://www.deadalnix.me/2016/09/24/introducing-merklix-tree-as-an-unordered-merkle-tree-on-steroid/);
  * Merkle trees with constraints on the position of an element in the
    tree may be able to produce proof of absence - some details on the
    internal structure of the tree are needed (TODO find a reference).
    Merkle prefix trees are more constrained than general Merkle trees
    on the position of elements; Merkle compact prefix trees are even
    more constrained - deterministic;
  * In order to prevent a proof of existence to be presented as proof
    of absence (see comments
    [here](https://www.deadalnix.me/2016/09/24/introducing-merklix-tree-as-an-unordered-merkle-tree-on-steroid/)),
    any one of the following solutions shall be employed:
    * A known detail in the structure of the Merkle tree that prevents
      that;
    * The combination of fixed length of the key and known structure
      of the length of the path represented by the proof.
  * TO-BE-CONFIRMED as required for production rather than optimal solution, depending on open question of proof of absence.

* Persistence;

* Space used only once for shared subtrees;
  * This is useful for not wasting large amount of space when storing
    internally in the node the state trees, that are meant to be
    almost the same from a block to the next.

* Garbage collection;
  * This is needed because when the node changes followed fork, the
    state trees data stored for blocks in the old fork but not in
    the new one can be collected;
  * This is needed because temporary nodes are usually created during
    application of transactions.
    * Avoiding intermediate nodes would be possible, but would
      increase code complexity both (1) in the application code
      processing the transactions, and (2) in the tree code (that
      would require parallel insertions/deletions/update in order to
      avoid temporary nodes).

* Erlang bindings.

### Optimal solution

All the requirements for production environment, plus the following.

* Merkle tree whose root hash is dependent only on the data - not on
  the order of the updates;
  * This may enable parallelization of application of some
    transactions in the block;
  * This may ease block sharding.

* Ability to persist nodes by direct key in the persistency layer,
  i.e. without requiring the persistency layer to generate an
  identifier at each insert;
  * This is useful for reducing coupling on persistency layer;
  * This may ease storing nodes only once - even in case of full
    rebuild of tree from scratch;
  * This may be achieved by using as key the hash of the node.

* *Parametrized* persistence;
  * This is useful for enabling changing persistence layer.

* Merkle tree data structure that is already established;
  * This would reduce implementation effort in various languages;
  * This may reduce documentation effort;
  * An opportunity is using Ethereum's "modified Merkle Patricia tree"
    (a Merkle compact prefix tree), that:
    * Is independent of the order of the updates;
    * Is persisted;
    * Reuses space for shared subtrees;
    * Persists nodes by direct key;
    * Does *not* support garbage collection though (at least it is not
      documented), hence requires further logic implemented.

* Performance.
  * This may consider native (e.g. C) implementations;
  * This may include in-memory caching;
  * This may include parallel insertions and/or deletions;
  * This may include the kind of tree e.g. max number of children (2
    vs. 16), compact prefix tree vs. other.

## Summary of the available Merkle tree implementations

This is a summary of the [evaluated Merkle tree
implementations](#merkle-tree-implementations).

TODO integrate

### Best available alternative

The best available Merkle tree implementation alternative is
https://github.com/KrzysiekJ/gb_merkle_trees . The points requiring
attention are:

* The internal structure documentation is not exhaustive, hence
  reproducing the computation of the root hash would require some
  reverse engineering;

* The data structure resides fully in memory;

* The root hash depends on the order of the updates.

## Next steps

TODO

## Context

### Definition of data structures related to Merkle trees

A Merkle tree is ["a tree in which every non-leaf node is labelled
with the cryptographic hash of the labels or values (in case of
leaves) of its child
nodes"](https://en.wikipedia.org/wiki/Merkle_tree).

A trie, "also called digital tree and sometimes radix tree or prefix
tree", is a tree where ["no node ... stores the key associated with
that node; instead, its position in the tree defines the key with
which it is associated"](https://en.wikipedia.org/wiki/Trie).

A radix tree ["(also radix trie or compact prefix tree) is a data
structure that represents a space-optimized trie in which each node
that is the only child is merged with its
parent"](https://en.wikipedia.org/wiki/Radix_tree).

A Patricia tree is a binary prefix tree, described in the paper
["Practical Algorithm to Retrieve Information Coded in
Alphanumeric"](https://www.mathcs.emory.edu/~cheung/papers/XML/PatriciaTrie-JACM1968.pdf).
It is unclear whether it is a binary *compact* prefix tree
([Wikipedia](http://en.wikipedia.org/wiki/Patricia_tree) seems not
reliable on this point, and from the paper is not immediately clear).

### Merkle trees in blockchains

#### Bitcoin

##### Usage of Merkle trees

Bitcoin uses Merkle trees for summarizing in the block header the
transactions in the block - see the description of the block in
section "Reclaiming Disk Space" of the
[paper](https://bitcoin.org/bitcoin.pdf).

##### Merkle tree definition

The Merkle tree used by Bitcoin for transactions is a *binary* Merkle
tree.  For references, see:
* Sections "Reclaiming Disk Space" and "Simplified Payment
  Verification" of the [paper](https://bitcoin.org/bitcoin.pdf);
* [Codebase](https://github.com/bitcoin/bitcoin/blob/v0.14.2/src/consensus/merkle.cpp#L20-L26);
* [Documentation of transaction data in
  block](https://bitcoin.org/en/developer-guide#transaction-data)
  ("the merkle tree is constructed by pairing each txid with one other
  txid and then hashing them together");
* [Community
  wiki](https://en.bitcoin.it/wiki/Protocol_documentation#Merkle_Trees);
* [Ethereum
  wiki](https://github.com/ethereum/wiki/wiki/White-Paper#merkle-trees).

##### Considerations

Why Merkle trees in Bitcoin?  For the sake of sustainability and
scalability by enabling ["Simplified Payment
Verification"](https://bitcoin.org/bitcoin.pdf) by "light nodes".  See
also the [Ethereum
wiki](https://github.com/ethereum/wiki/wiki/White-Paper#merkle-trees).

#### Ethereum

##### Usage of Merkle trees

Ethereum uses Merkle trees for summarizing in the block header the
transactions, state and receipts in the block - see section "4.3. The
Block" in the [yellow paper](http://yellowpaper.io/), the
[wiki](https://github.com/ethereum/wiki/wiki/Patricia-Tree#tries-in-ethereum)
and section "Merkle proofs in Ethereum"
[here](https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/).

The state tree in a block is meant to represent the state after
application of the transactions in the block.  The consistency of the
state tree with the transactions tree exploits the root hash of the
Merkle state tree - see [how block validation in Ethereum relates to
Merkle
trees](https://github.com/ethereum/wiki/wiki/White-Paper#blockchain-and-mining).

##### Merkle tree definition

Ethereum's Merkle tree is defined in "Appendix D. Modified Merkle
Patricia Tree" of the yellow paper, and in the
[wiki](https://github.com/ethereum/wiki/wiki/Patricia-Tree).  See also
related
[tutorial](https://github.com/ethereum/wiki/wiki/%5BEnglish%5D-Patricia-Tree).
It uses the [RLP](https://github.com/ethereum/wiki/wiki/RLP) encoding.

Ethereum's "modified Merkle Patricia tree" is a Merkle compact prefix
tree with internal nodes having up to (and including) 16 children -
the key is considered nibble by nibble.  The key is 32 bytes long.
The hashing algorithm is SHA-3 (Keccak).

Ethereum's "modified Merkle Patricia tree" optimizes space (as a
compact prefix tree) "in the case of multiple keys sharing the same
prefix or in the case of a single key having a unique suffix" by
providing two dedicated node types in addition to "branch":
"extension" and "leaf" (see "Appendix D. Modified Merkle Patricia
Tree" of the yellow paper).  Each leaf node contains a value,
too. Each branch node may contain a value.

Ethereum's defines storing the nodes of the "modified Merkle Patricia
tree" by hash, relying on SHA-3 collision resistance - see "Appendix
D. Modified Merkle Patricia Tree" and "D1. Trie Database" of the
yellow paper.

##### Considerations

Ethereum's "modified Merkle Patricia tree" is a *compact* prefix tree,
rather than a plain prefix tree, in order to optimize space of storage
and time of operations for sparse trees - see
https://github.com/ethereum/wiki/wiki/Patricia-Tree#main-specification-merkle-patricia-trie

Ethereum uses its "modified Merkle Patricia tree", rather than a
binary Merkle tree, in order to:

* Quickly calculate the new tree root after inserting or deleting a
  node - not just changing an existing node - efficiently (see
  [wiki](https://github.com/ethereum/wiki/wiki/White-Paper#blockchain-and-mining),
  and section "Patricia Trees"
  [here](https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/));
  * This property comes from being a *prefix* tree, rather than a
    plain tree.

* Bound the depth of the tree (see section "Patricia Trees"
  [here](https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/));
  * This property comes from being a *prefix* tree, rather than a
    plain tree, and from having a key of bound size (32 bytes -
    considered nibble by nibble).

* Make "the root of the tree" dependent "only on the data, not on the
  order in which updates are made" (see section "Patricia Trees"
  [here](https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/)).
  * This property comes from being a *compact* prefix tree. This may
    alternatively have been achieved by any prefix tree with a
    well-defined deterministic internal structure.

Ethereum stores the nodes by hash in order:
* Not to require generating a pointer for each node to be stored
  before including it in the parent node (TODO find a reference);
* To reduce space used for pointing to other nodes (as the hash acts
  as both hash and pointer to storage) (TODO find a reference);
* Not to store the same subtree twice, even if e.g. rebuilding the
  tree (TODO find a reference).

Why is Ethereum's "modified Merkle Patricia tree" a compact prefix tree with internal nodes having up to *16* children, rather than 2? TO-BE-CLARIFIED (proposal: it reduces the height, hence the number of lookups, for non-sparse subtrees)

##### Yellow paper

Ethereum's yellow paper can be retrieved in several versions from
several sources:
* [Source](https://github.com/ethereum/yellowpaper);
* Latest PDF generated from source, meant to be retrievable from two
  alternative locations:
  * [1 - apparently more up-to-date e.g. changed formula
    numbers](https://ethereum.github.io/yellowpaper/paper.pdf);
  * [2](http://yellowpaper.io/) - apparently the same as
    [3](http://gavwood.com/paper.pdf).

## Evaluated libraries

### Merkle tree implementations

#### https://github.com/KrzysiekJ/gb_merkle_trees

Language: Erlang

See context in ["Writing a cryptocurrency in Erlang" (Jul
2017)](http://erlang.org/pipermail/erlang-questions/2017-July/092980.html)
(see [HTML
version](https://datproject.org/dat://0284a58ef3a03bd6628720934e3628b3ea748384f98a8c76006a67264d3de00d/contents/erlang-currency.html))
and [new email (Aug
2017)](http://erlang.org/pipermail/erlang-questions/2017-August/093004.html).

Pros:
* Store and lookup
* Root hash
* Proof

Cons:
* Documentation of internal structure is not exhaustive
* Root hash apparently dependent on order of updates - because
  (general balanced) tree and not balanced on deletion
* In-memory

#### https://github.com/exthereum/merkle_patricia_tree

Language: Elixir

Pros:
* Aims at Ethereum's tree - apparently as in http://yellowpaper.io/
  ([equation 178 is expected to define `n(I,
  i)`](https://github.com/exthereum/merkle_patricia_tree/blob/0a659a88308a85fd0d71a7e4b8b5626f05e2dab1/lib/trie/storage.ex#L15))
* Nibble as prefix
* Support for multiple roots
* Support for persistency layer

Cons:
* Lack of support for proof

#### https://github.com/okeuday/trie

Language: Erlang

Michael Truog's implementation of PATRICIA trie.

Pros:
* OTP [`dict`](http://erlang.org/doc/man/dict.html) API
* Load tested

Cons:
* Not Merkle
* In-memory

#### https://github.com/ferd/merklet

Language: Erlang

Fred Hebert's reimplementation of a Riak Merkle tree module.

It is meant at diffing trees.

Pros:
* Optimized sparse trees

Cons:
* Lack of support for read
* Lack of support for proof
* In-memory
* Lack of support for storage of value (only its hash is stored)
* Lack of support for storage of non-hashed portion of value
* Hardcoded byte as prefix (as opposed to e.g. nibble)
* It requires refreshing e.g. type of `#inner.children` is out-of-date

#### Riak Merkle tree implementations

Language: Erlang

https://github.com/basho/riak_core/blob/2.1.9/src/hashtree.erl
https://github.com/basho/riak_core/blob/2.1.9/src/hashtree_tree.erl

Please refer to Fred Hebert reimplementation https://github.com/ferd/merklet

#### https://github.com/stampery/elixir-merkle

Language: Elixir

Pros:
* Proof

Cons:
* Storage of key only
* Assumption of single Merkle root

#### https://github.com/yosriady/merkle_tree

Language: Elixir

Pros: -

Cons:
* Supports only tree creation

### Ethereum's RLP encoding implementations

#### https://hex.pm/packages/ex_rlp (https://github.com/exthereum/ex_rlp)

Language: Elixir

#### https://hex.pm/packages/rlp (https://github.com/paulperegud/erlp)

Language: Erlang
