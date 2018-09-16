# Card Transaction Types
## Issuance
An Issuance Transaction is a CardTransfer transaction which originates from a Dealer for a Deck which was spawned by that Dealer.  A Dealer of a Deck may not be the recipient of a CardTransfer transaction for a Deck which they spawned.
## Transfer
Cards are sent between users via CardTransfer transactions. 
## Burn
A card is considered burned when the cryptocurrency transaction is sent to a provably un-spendable address, or an address which is derived deterministically from a set of data and has no corresponding private key.  The most common type of burn address is derived from a SHA256 hash of the UUID of the Deck containing the card.
