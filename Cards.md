# Card Transaction Types
## Issuance
An Issuance Transaction is a CardTransfer transaction which originates from a [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealer) for a [Deck](https://github.com/bryceweiner/Infiniti/wiki/Deck) which was spawned by that [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealer).  A [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealer) of a [Deck](https://github.com/bryceweiner/Infiniti/wiki/Deck) may not be the recipient of a CardTransfer transaction for a [Deck](https://github.com/bryceweiner/Infiniti/wiki/Deck) which they spawned.
## Transfer
Cards are sent between users via CardTransfer transactions. 
## Burn
A card is considered burned when the cryptocurrency transaction is sent to a provably un-spendable address, or an address which is derived deterministically from a set of data and has no corresponding private key.  The most common type of burn address is derived from a SHA256 hash of the UUID of the Deck containing the card.
