# Bloqly Consensus Algorithm

_TLDR: this is Proof of Activity (PoA) with some BFT sugar inspired by DPoS, TaPoS, Aura and Tendermint. Is there an algo name I forgot to add?_

## Definitions

* **proposer** - blockchain account responsible for producing new block
* **vote** - a message from a validator that he agrees on previous block
* **quorum** - number of votes necessary to achieving majority, usually 2/3+ of total number of  validators, but can be configured
* **LIB** - last irreversible block
* **round** - voting round, when selected producer can produce a block
* **R** - duration of a round

## Voting

Each round all block producers create votes on the best last block they are aware of and send these votes to all nodes.

Best last block is calculated as the following:
```
select from Blocks order by
height desc
diff desc
weight desc
round asc
hash asc

```

Where
* height - the block height
* diff - the number of unique votes comparing to the previous block, the bigger the better
* weight - the cumulative number of all votes of all validators starting from genesis block, the bigger the better
* round - the round block was produced on, prefer the earlier ones
* hash - the block hash

Restrictions:

* Validator can only vote for a single block with the same height

## Producing blocks

Time is divided into rounds of duration R and block producers are selected in round robin fashion to produce next block in each round.

Restrictions:
* Block producer should not produce block not in his round, such blocks will be rejected.
* Block producer should not produce more than 1 block for a height.

## Transactions, TaPoS

Each block has property LIB - last irreversible block in it's branch of blockchain.
All transactions should reference a block such that its height <= LIB height.
When produce a new block, validator should include in it all the transactions which are referencing it's LIB or parent blocks to the some pre-configured depth.

## Finality

Under imperfect network condition this algorithm should behave almost like standard DPoS, with some improvements as the best block selection function has new inputs like diff, weight and round.

If the state of network is good, each block can contain >quorum votes. In this case 2 such consecutive blocks will create situation similar to successful  pre-commit and commit rounds in pBFT and all nodes can agree to move the LIB to the last block.

## Blockchain size

As each block should include as many validators signatures as possible, it raises concerns of node performance and blockchain size.

Bloqly will use Schnorr signatures as described in https://github.com/sipa/bips/blob/bip-schnorr/bip-schnorr.mediawiki

It will allow batch validation and compact multisignatures.

## But will it work?

The proof of concept shows some quite promising results, lets see.



_Inspirations:_

https://steemit.com/dpos/@dantheman/dpos-consensus-algorithm-this-missing-white-paper

https://tendermint.com/static/docs/tendermint.pdf

https://bravenewcoin.com/assets/Uploads/TransactionsAsProofOfStake10.pdf



https://wiki.parity.io/Aura






