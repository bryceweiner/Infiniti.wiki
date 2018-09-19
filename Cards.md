# Card Transaction Types
Message declaration: (https://github.com/bryceweiner/Infiniti/blob/master/infiniti/protocol/protobuf/ip_card.proto)

## Issuance
An Issuance Transaction is a CardTransfer [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) which originates from a [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) for a [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) which was spawned by that [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers).  A [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) of a [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) may not be the recipient of a CardTransfer [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) for a [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) which they spawned.
## Transfer
Cards are sent between users via CardTransfer [messages](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages). 
## Burn
A card is considered burned when the cryptocurrency transaction is sent to a provably un-spendable address, or an address which is derived deterministically from a set of data and has no corresponding private key.  The most common type of burn address is derived from a SHA256 hash of the UUID of the Deck containing the card.
