# Card Transaction Types
## Issuance
An Issuance Transaction is a CardTransfer transaction which originates from a [Dealer](https://github.com/bryceweiner/Infiniti/wiki/The-Dealer) for a [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck) which was spawned by that [Dealer](https://github.com/bryceweiner/Infiniti/wiki/The-Dealer).  A [Dealer](https://github.com/bryceweiner/Infiniti/wiki/The-Dealer) of a [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck) may not be the recipient of a CardTransfer transaction for a [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck) which they spawned.
## Transfer
Cards are sent between users via CardTransfer transactions. 
## Burn
A card is considered burned when the cryptocurrency transaction is sent to a provably un-spendable address, or an address which is derived deterministically from a set of data and has no corresponding private key.  The most common type of burn address is derived from a SHA256 hash of the UUID of the Deck containing the card.
