## Cuckoo Cycle PoW

We use the [Cuckoo Cycle PoW algorithm of John Tromp](https://github.com/tromp/cuckoo). It is an egalitarian PoW algorithm in the sense that it utilising memory latency as a challenge as opposed to CPU power and memory latency times do not show as rapid development as the speed of CPUs. The algorithm searches for 42-cycles between a large number of nodes that are connected based on the hash of the header and a nonce.

4 versions of Cuckoo are used: the two algorithms mean_miner and lean_miner, both with two graph sizes: 16 and 28. The mean algorithm is roughly 4 times faster but requires a higher memory footprint.

## Using 64-bit nonces with Cuckoo

Cuckoo originally uses 32-bit nonces inserted at the end of its 80-byte buffer.
This buffer is hashed into the keys used by the main algorithm.

We insert our 64-bit Nonce right after the hash of the block header We base64-encode both the hash of the block header and the nonce and pass the resulting command-line friendly string with the -h option to Cuckoo.

The SHA256 hash is 32 bytes (44 chars base64-encoded), the nonce is 8 bytes (12 chars base64-encoded). That leaves plenty of room (80 - 56 = 24 bytes) for cuckoo to put its nonce (which will be 0 in our case) in.

(Base64 encoding: see [RFC 3548, Section 3](https://tools.ietf.org/html/rfc3548#page-4):
 converts every triplet of bytes to 4 characters: from N bytes to 4*ceil(N/3) bytes.)

Like Cuckoo, (and unlike the way we hash the header) we use little-endian for the Nonce.