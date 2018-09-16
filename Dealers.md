A new address is created in the user’s wallet which is then used to create and sign the transaction of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) creation [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages).  This address is known as the Dealer.  A Dealer registers an [Identity](https://github.com/bryceweiner/Infiniti/wiki/Identity) in order to create [Decks](https://github.com/bryceweiner/Infiniti/wiki/Decks). An [Identity](https://github.com/bryceweiner/Infiniti/wiki/Identity) is an Infiniti [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) which contains:
- A protocol version
- A RFC4122 UUID
- An ECDSA public key
- A RSA public key
- A JSON object of optional information
  - Real name
  - Organization name
  - Email address
  - IPFS Content ID for an image

Once the creation [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) is confirmed on the blockchain, a [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) is considered “active” and may create a valid [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) of [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards). 
