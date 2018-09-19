Message declaration: (https://github.com/bryceweiner/Infiniti/blob/master/infiniti/protocol/protobuf/ip_deck.proto)

A Deck describes the features and facets of the [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards) contained in the Deck. A Deck is described by:
- A RFC4122 UUID
- The number of decimal places into which a [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) may be divided
- The issuance mode for [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards) in the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks)
  - NONE – No [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards) may ever be issued
  - CUSTOM – A custom client implementation is required
  - ONCE – Only one issuance transaction may be created by the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers)
  - MULTI – Multiple issuance transactions may be created by the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers)
  - MONO – All [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) transactions are amounts defaulted to 1
  - SINGLETON – A special MONO deck where the initial [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) transfers are serialized with RFC4122 UUIDs
- Asset specific metadata
- The XTO transaction fee to be paid to have a [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) transfer [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) considered as valid (may not be less than 0.001XTO)
