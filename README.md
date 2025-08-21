# Minimal Account Abstraction

# Table Of Content

- [Minimal Account Abstraction](#minimal-account-abstraction)
- [Table Of Content](#table-of-content)
- [Introduction](#introduction)
- [About](#about)
- [What to Expect In This Repo](#what-to-expect-in-this-repo)
- [How To Clone The Repo](#how-to-clone-the-repo)
  - [Installation](#installation)
  - [Quickstart](#quickstart)
    - [Vanilla Foundry](#vanilla-foundry)
      - [Deploy - Arbitrum](#deploy---arbitrum)
      - [User operation - Arbitrum](#user-operation---arbitrum)
    - [zkSync Foundry](#zksync-foundry)
- [Socials](#socials)

# Introduction

Account Abstraction(AA) is a concept which allows the execution of transactions with out the use of EOAs, or better still, it’s a concept that allows the use of other things to execute/ sign a transaction with the use of smart contracts. We can go wild with our ideas so far it’s codeable. In this repo, we looked at AA on Ethereum and ZkSync era, creating minimal projects on this concept.

# About

Account abstraction is a blockchain technology that allows users interact with the blockchain using smart contracts as their accounts , instead of the traditional external owned accounts (EOA's) controlled by private keys. This approach aims to improve user experience, enhance security, and introduce more flexibility in how users manage their blockchain accounts. 

# What to Expect In This Repo

As it was subtly mentioned in the intro- A Minimal Account Abstraction project on Ethereum and ZkSync era.
The minimal AA on Ethereum makes use of an Entry point and alt meme pool, while it is native to ZkSync era (directly from our desired signer, coded in a smart contract to the blockchain).

# How To Clone The Repo

## Installation

```bash
git clone https://github.com/PatrickAlphaC/minimal-account-abstraction
cd minimal-account-abstraction
make
```

## Quickstart 

### Vanilla Foundry

```bash
foundryup
make test
```

#### Deploy - Arbitrum

```bash
make deployEth
```

#### User operation - Arbitrum

```bash
make sendUserOp
```

### zkSync Foundry

```bash
foundryup-zksync
make zkbuild
make zktest
```

# Socials
Follow me on X ![X (formerly Twitter) Follow](https://img.shields.io/twitter/follow/mibunna)

