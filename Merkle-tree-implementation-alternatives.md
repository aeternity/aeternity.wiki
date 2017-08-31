The following evaluates available Merkle tree implementations.

## Table of Contents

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

## Technical requirements for Merkle tree implementations in Aeternity

* Merkle tree able to store, lookup, compute root hash predictably by
  performing updates in a specific order, return proof in a verifiable
  format;

  * (Nice to have) Merkle tree with documented internal structure - so
    that root hash can be reproduced by distinct implementation by
    application of updates in same order;

  * (Nice to have) Merkle tree whose root hash is dependent only on
    the data - not on the order of the updates (this may enable future
    parallelizations).

* Space used only once for shared subtrees;

* Persistence;
  * (Nice to have) *Parametrized* persistence.

* Language: Erlang, or another language in the Erlang ecosystem
  e.g. Elixir.  Other languages may be considered for the sake of
  performance;

* Garbage collection.

## Summary of the available Merkle tree implementations

### Best available alternative

The best available Merkle tree implementation alternative is
https://github.com/KrzysiekJ/gb_merkle_trees . The points requiring
attention are:

* The internal structure documentation is not exhaustive, hence
  reproducing the computation of the root hash would require some
  reverse engineering;

* The data structure resides fully in memory;

* The root hash depends on the order of the updates.

### Desirable alternative

A desirable Merkle tree implementation alternative, not available yet,
would:

* Have a well-documented internal structure (so that root hash can be
  reproduced by distinct implementation);

* Have a root hash independent from the order of the updates;

* Be persisted, while:
  * Reusing space for shared subtrees;
  * Support garbage collection.

An opportunity is using Ethereum's "modified Merkle Patricia tree" (a
Merkle compact prefix tree), that:
* Is well documented, so not to have to rewrite documentation;
* Is independent of the order of the updates;
* Is persisted;
* Reuses space for shared subtrees;
* Does *not* support garbage collection though (at least it is not
  documented), hence requires further logic implemented.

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
