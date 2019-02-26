# Base aepp

## Introduction
The base aepp is æternity's official user centric aepp which functions as a wallet, aepp browser, identity manager. Its goal is to offer users an easy access to the aeternity blockchain and make use of its core features. The team's goal is to translate those core features into daily usable features which are solving use cases and adding value to our users.

[Live version](https://base.aepps.com) • [Stage version](http://stage-identity.aepps.com) • [MVP version](mvp.origin.aepps.com)

## Current features (v0.7.0.)

### Identity Management
1. Claiming an account 
1. Generating Mnemonic Phrase
1. Recovering Lost Accounts
1. Generating Derived Accounts (sub accounts)
1. Activate sub account

### Wallet
1. Send transactions (by entering address, selecting from contacts or scanning QR Code)
1. Receive (by showing QR Code)
1. Calls the token migration contract and shows how many tokens are in migration (and locked)

### Hardware wallet
1. Ledger via USB (Base app Desktop)

### æpp browser
1. decentralised aepp can run in the base aepp
1. aepps can access accounts (read active public key)
1. aepps can prepare transactions
1. aepps can prepare smart contract method calls

Identity Management currently consist of claiming a PK & SK, which we call accounts. Users are able to generate a mnemonic phrase in order to securely recover lost accounts.

Wallet functionalities consist of sending and receiving funds, between the users main account and derived sub accounts, or to other accounts by scanning their address via a QR code or to saved contacts within the aepp.

From v0.7.0. the base aepp offers external aepps (as we call decentralised apps on aeternity) to run within the base aepp. This allows aepp developers the functionality to read users accounts (private keys) and prepare transactions, which the aepp may need for any use case they come up with. In addition to the base aepp can sign of any smart contract method call the aepp makes. 

On the end users side, the user can in the aepp browser a (for now) curated list of available aepp compatible with the aeternity blockchain. In the future we want to have a decentralised registry of available aepps, from which we show the popular ones directly in the aepp browser (later more on that)

Originally the base aepp is mainly aiming for end users who are handling smaller amounts of funds in order to do small transactions and using aepps. In order to expend the target group with users who are handling bigger amounts of funds, we've integrated Ledgers hardware wallet solution. As the Ledger Nano S works over USB, the integration only works with the Desktop Version of the base aepp.