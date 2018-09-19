# Local State Consensus
Independent data consensus is a unique function of a cryptocurrency and that which produces the global state.  A second layer protocol, or "metaprotocol", such as Infiniti adds an additional layer of consensus, that of the data objects created by the protocol.  The validity of these data objects is derived from the operation of the underlying blockchain layer.  Due to the fact that is a function of block creation, as the global state only changes with the introduction of new data as a new block in the chain, protocol data objects consumed by applications may then provide access to the global state for any given moment in time if they are valid.  For data objects this creates a local state:
- Unregistered - The data object has been created locally but not submitted to the network
- Mempool - The data object has been submitted to the network but has not entered a block
- Pending - The data object has entered a block but is not yet confirmed
- Active - The data object is fully confirmed in the blockchain.

# Global State Consensus
Global state consensus consists of only Active protocol objects.  Consensus validity of an object itself has several layers:
- Blockchain consensus - Determine if the object is Active
- Protocol consensus - The existence of the object conforms to all protocol rules for that object
- Application consensus - The existence of the object meets requirements for a specific protocol application

**Any object which fails any layer of consensus may be ignored in the global state.**
## Blockchain Consensus
Protocol consensus for the Infiniti protocol begins with the structure of the [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) transaction. All [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) transactions must contain:
- An Infiniti [OP_RETURN key](https://github.com/bryceweiner/Infiniti/wiki/Operation#op_return-key)
- Pay a 0.001XTO fee
- A valid Infiniti protocol [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) in the transaction data (comment) field.
  - A valid Infiniti object is also unique.  No UUID may be duplicated or reused across any object.
## Protocol Consensus
### Identity
The [Identity](https://github.com/bryceweiner/Infiniti/wiki/Identity) object requires the simplest consensus beyond the blockchain layer.  It's sole additional requirement is that the public key being registered is unique.
### Deck
[Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) object consensus requires that the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) be a valid [Identity](https://github.com/bryceweiner/Infiniti/wiki/Identity) object.  In addition, a valid [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) is one which matches the UTXO being consumed to fund the [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) transaction containing the creating the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) object proving the indicated [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) is the issuer of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks).
### Card
[CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transactions at the Application Consensus level have a different meaning depending upon:
- If the [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) transfer [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) originated from the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) from which cards are transferred, or
- If the destination of the [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) transfer is to be the Dealer of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks).

#### Balance
A balance is the total amount of a specific asset sent to an address, minus the total amount of that asset sent from that address. 

A valid [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) [message](https://github.com/bryceweiner/Infiniti/wiki/Operation#messages) does not contain an amount which exceeds the balance of the originating address.

**Note: unlike [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) spawn transactions which require the fee be paid from the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) address, the fees for [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transactions may be paid from any address in an Infiniti wallet.**
### Metaproof
### Claim
### Vote
## Application Consensus
### Register Dealer
### Spawn Deck
### Issue Cards
An Issuance transaction is a [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transaction which originates from the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) from which [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards) are to be transferred.  **All [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transactions originating from a [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) are considered Issuance transactions, and are validated in accordance with the Issuance Mode of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks).**  As such, [Dealers](https://github.com/bryceweiner/Infiniti/wiki/Dealers) may not be recipients of [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transactions, as such assets will unable to be transferred again, and as such the assets sent to the address of a [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) which issued the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks) are considered destroyed or "burnt" (see below).

**Note: As the number of addresses which may be included in a batch may not match the total intended distribution, it is not recommended that batching be used for Issuance transactions unless the receiving addresses are to be used for wider distribution.**
### Transfer Cards
A [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transaction is one in which a user reassigns an amount of assets to another address.  A user may not reassign an amount of an asset greater than that amount which has been sent to their address, subtracting those assets sent from that address in previous [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transactions (which creates a balance).  The public key which signs the blockchain transaction must match the address to which the assets were initially sent. 

**[CardTransfers](https://github.com/bryceweiner/Infiniti/wiki/Cards) may be performed in batches**, where two arrays are provided: one of amounts and one of destination addresses.  The two arrays must be of equal length and the sum of the amounts must not exceed the balance of assets held by the address issuing the [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) message.  As each address then corresponds to an amount, the amount to be transferred to each address is the amount within the amount array with the same index as the address in the address array. 

**Note: As the limit to the data which is attached to an XTO transaction is 1024 bytes, there is a maximum number of addresses to which assets may be reassigned per batch.  Large distributions may require several [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) batch transactions.**
### Burn Cards
A Burn transaction is a [CardTransfer](https://github.com/bryceweiner/Infiniti/wiki/Cards) transaction in which [Cards](https://github.com/bryceweiner/Infiniti/wiki/Cards) are returned to the [Dealer](https://github.com/bryceweiner/Infiniti/wiki/Dealers) of the [Deck](https://github.com/bryceweiner/Infiniti/wiki/Decks), rendering those assets unspendable.
### Issue Metaproof
### Claim Metaproof
#### On Chain
#### Off Chain
### Create Vote
### Cast Vote