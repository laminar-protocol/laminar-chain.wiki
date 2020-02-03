<!-- TOC -->

- [1. Overview](#1-overview)
- [2. Guide](#2-guide)
  - [2.1. Check Membership (via Polkadot-UI)](#21-check-membership-via-polkadot-ui)
  - [2.2. Set Up an Oracle Server](#22-set-up-an-oracle-server)
  - [2.3. Request for Membership](#23-request-for-membership)

<!-- /TOC -->

# 1. Overview
Oracles provide pricing information for assets trading on LaminarChain. A `Oracle Membership` is set up to whitelist trusted oracle operators provide price feeds. Anyone can set up an oracle server to provide price feeds to the system, but at this stage of the governance process, the server will need to be added to the `Oracle Membership` by sudo account and later be replaced by council voting.

Due to criticality of sound oracles, we are taking a phased approach to decentralizing our oracle system, and starting with a Proof-of-Authority type of oracle setup during bootstrap. We are watching closely the governance standards and technical progression in the space, and will gradually improve this. [More details see](https://github.com/laminar-protocol/laminar-chain#63-oracle-implementation)

# 2. Guide
Below are simple guidelines for
1. Check Membership
2. Set Up an Oracle Server 
3. Request for Membership 

## 2.1. Check Membership (via Polkadot-UI)
![Check](./img/oracleMembership.png)

## 2.2. Set Up an Oracle Server  
The default oracle server we are using is open sourced [here](https://github.com/laminar-protocol/oracle-server). 
Follow the instructions there to set up environment variable, build and start the server. 

- `SUB_KEY_SEED`: is the hex raw seed of your oracle server account. Make sure it has enough LAMI for transaction fees.
- `SUB_ENDPOINT`: testnet `wss://testnet-node-1.laminar-chain.laminar.one/ws`
- `PRICE_FEED_INTERVAL_MS`: price feed interval in milli seconds
- `FEED_LAMINAR`: as `true`

![Check](./img/oracle_feedsuccess.png)
![Check](./img/oracle_tx.png)

## 2.3. Request for Membership 
Membership is by invitation only. If you would like to become an oracle provider, please submit your interest [here](https://forms.gle/ycBvTorWv4c25ddc8)