A new address is created in the user’s wallet which is then used to create and sign the transaction of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck) creation message.  This address is known as the Dealer.  A Dealer registers an Identity in order to create [Decks](https://github.com/bryceweiner/Infiniti/wiki/The-Deck). An Identity is an Infiniti transaction which contains:
- A protocol version
- A RFC4122 UUID
- An ECDSA public key
- A RSA public key
- A JSON object of optional information
  - Real name
  - Organization name
  - Email address
  - IPFS Content ID for an image

Once the creation transaction is confirmed on the blockchain, a Dealer is considered “active” and may create a valid [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck) of [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards). 
