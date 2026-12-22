# foundry-election-system
# Overview

A decentralized Election smart contract built with Solidity and tested using Foundry. Features candidate registration, secure voting, access control, winner determination, and deployment on Polygon Amoy Testnet.

## PolygonScan Verification Proof

[Verified Smart Contract] 
https://amoy.polygonscan.com/address/0xe10ef9c59d33fc9b2b5a3eb8cbaa75ec74d543a7#code

[Deployment Transaction]
https://amoy.polygonscan.com/tx/0xb608e8148f4e51e4c374f4d2014d7cb43bef3a9ca93bc54cec7963003b53a646 

## Features

- Owner-controlled candidate registration
- One vote per wallet address
- Duplicate and invalid vote prevention
- Winner determination
- Event logging and public vote counts


## Deployment & Verification

The Election smart contract was deployed on the Polygon Amoy Testnet using Foundry.
The contract's source code was successfully verified on PolygonScan with an Exact Match.

### Deployment Details
- **Network:** Polygon Amoy Testnet
- **Contract:** Election.sol
- **Deployment Tool:** Foundry
- **Deployment Status:** Successful
- **Source Code Verification:** Verified (Exact Match)
- **Contract Address:** 0xE10eF9C59d33Fc9B2b5a3EB8cBAa75Ec74D543a7

## Tech Stack

- **Solidity:** Smart contract development
- **Foundry:** Smart contract testing and deployment
- **Anvil:** Local blockchain deployment
- **Polygon Amoy Testnet:** Public testnet deployment
- **PolygonScan:** Contract verification and transaction tracking
- **MetaMask:** Wallet management and transaction signing
- **VS Code (WSL):** Development environment

## How to Deploy

### 1. Compile the Contract

```bash
forge build
```

### 2. Run Foundry Tests

```bash
forge test --match-path test/Election.t.sol
```

### 3. Configure Deployment

Set up a Metamask wallet with test POL on Polygon Amoy.
Configure the following environment variables:

```env
RPC_URL=https://polygon-amoy-bor-rpc.publicnode.com
PRIVATE_KEY=YOUR_PRIVATE_KEY
```
### 4. Deploy to Polygon Amoy

Load the environment variables:

```bash
source .env
```

Deploy the contract:

```bash
forge create src/Election.sol:Election \
--rpc-url $RPC_URL \
--private-key $PRIVATE_KEY
```

### 5. Verify Deployment

View the deployed contract on PolygonScan:

https://amoy.polygonscan.com/


## Verification Evidence

All deployment, contract verification, and Foundry testing screenshots are available in the [screenshots](./screenshots) folder.

## Acknowledgements

This project was initially inspired by a Solidity election
smart contract tutorial by 
AI assistance was also used during the development of
Foundry unit tests.
The Foundry testing workflow, local Anvil deployment,
Polygon Amoy testnet deployment, and PolygonScan
source-code verification were carried out independently.


## Author
**Nency Deshpande**
**GitHub: @nencysolidity** 


## Copyright & Usage

Copyright © 2026 Nency Deshpande. All rights reserved.

This project is published for portfolio review and
educational demonstration purposes.

No permission is granted to copy, modify, redistribute,
or commercially use the original code without prior
written permission from the copyright holder.

See LICENSE for complete usage terms.
