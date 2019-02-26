# Base aepp Roadmap

As the core features of the aeternity blockchain and the blockchain field evolves, the Base aepp plans to roll out more features in the future. This roadmap gives an overview of the planned features (longer terms)

## Wallets improvements
Transaction history supplied by the middleware will be integrated in the base aepp, showing minified tx information and quick link into the aeternity explorer.

## Next integrations of hardware wallets

1. AirGap Integration (offline signing)
We are integrating the aeternity wallets created in AirGap. For higher security, users can create a wallet on an offline secondary smartphone, from which the key pairs will never leave.

1. Trezor

1. Ledger Nano X
New Ledger device which can connect over bluetooth instead of USB. This will give our users the possibility to directly use a Ledger with a smartphone, without the interference of a desktop.


## Mobile Desktop Connection 
When the base aepp is visited in a desktop browser, the user needs to connect the base aepp on the smartphone over webrtc. For security reasons, we force the user only to store key pairs on 1 device in stead of on multiple. Transaction can be prepared on desktop, as the actual signing will take place on smartphone.

## Naming system
Human friendly representations of an account, which the user can claim himself. Instead of the ak_ ... s/he can claim a name such as myname.ae or fundmystartup.ae. As the protocol momentarily uses a .test system, date of implementation is tbd. 

## Base aepp as a browser extension / Reverse iFrame approach
Desktop aepps which need to access aeternity accounts, should have a way to prepare transaction and let the user sign the transaction on mobile. 

A browser extension which communicates with the base aepp on mobile, would be an option (different extension for every browser, more support, ..)

The other option is a reverse iFrame. A script every aepp developer can include which can communicate with the smartphone, as we are created with the mobile desktop connection.

## Native aepp (iOS & Android)

## KYC

## Decentralised aepp listing

## ERC20/Custom tokens

## Collectables