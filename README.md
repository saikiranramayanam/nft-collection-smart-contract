# ERC-721 NFT Collection — Smart Contract

This project is a simple and clean implementation of an ERC-721 NFT smart contract.
The goal is to show how an NFT system works: how NFTs are created, transferred, approved, and verified on blockchain.

Everything is tested using Hardhat, and the project also includes a Docker setup so anyone can run the tests with one command.

## 📌 What This Project Does

This contract allows:

✔ Minting NFTs

Only the admin (owner of the contract) can mint new NFTs.

✔ Maximum Supply Limit

You cannot mint more than the allowed max supply.

✔ Unique Token IDs

Each NFT has its own unique tokenId and owner.

✔ Transfers

Users can transfer NFTs they own to others.

✔ Approvals

You can approve another address or marketplace to transfer your NFT.

✔ Token Metadata

Each NFT returns a metadata URI like:

https://baseURI/<tokenId>.json

✔ Burn NFTs

An owner can destroy (burn) their NFT permanently.

✔ Pause Minting

Admin can pause and unpause the minting process if needed.

## 📁 Project Structure
contracts/
   NftCollection.sol        # Main NFT smart contract

test/
   NftCollection.test.js    # Automated tests for all features

Dockerfile                  # Allows running all tests inside a container
hardhat.config.js           # Hardhat setup
package.json                # Dependencies
README.md                   # Documentation

## 🧠 Simple Explanation of How It Works

When the contract is deployed, it sets a name, symbol, max supply, and base URI.

Only the admin can mint new NFTs.

Every time an NFT is minted:

Total supply increases.

Ownership is assigned.

A unique tokenId is recorded.

Anyone who owns an NFT can:

Transfer it

Approve someone else to transfer it

Burn it

The contract always checks:

The token exists

You are the owner

The action is allowed

The test suite confirms every feature works properly.

## ▶️ Running Tests (Without Docker)

Install dependencies:

npm install


Run tests:

npx hardhat test

## 🐳 Running Tests Using Docker

Build the image:

docker build -t nft-contract .


Run tests:

docker run nft-contract


This lets anyone test the contract without installing Hardhat or Node manually.

## 🔧 Technologies Used

Solidity

Hardhat

OpenZeppelin Contracts

Docker

Node.js

## 📌 Why This Project Is Useful

This project is a great example for:

Learning how NFTs work

Understanding ERC-721 standard

Practicing smart contract testing

Seeing how Docker makes blockchain projects reproducible

Preparing for interviews or blockchain roles

## ✍️ Author

Ramayanam Sai Kiran
