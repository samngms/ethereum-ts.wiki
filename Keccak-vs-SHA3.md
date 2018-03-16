I would say Ethereum is not very well documented. For example, in [devp2p](https://github.com/ethereum/devp2p/blob/master/rlpx.md#node-discovery), it mentions "sha3" but don't mix up, Ethereum uses Keccak, not SHA3. See this [link](https://ethereum.stackexchange.com/questions/559/why-arent-solidity-sha3-hashes-not-matching-what-other-sha3-libraries-produce)

> Ethereum uses Keccak hashing, which was submitted to the NIST competition for SHA3. It was subsequently selected as a winner in 2012, but the final standard was only released in August 2015.
