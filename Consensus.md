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
CardTransfer transactions have a different meaning depending upon:
- If the Card transfer message originated from the Dealer of the Deck from which cards are transferred, or
- If the destination of the Card transfer is to be the Dealer of the Deck.

**Note: unlike Deck spawn transactions which require the fee be paid from the Dealer address, the fees for CardTransfer transactions may be paid from any address in an Infiniti wallet.**
#### Transfer
A CardTransfer transaction is one in which a user reassigns an amount of assets to another address.  A user may not reassign an amount of an asset greater than that amount which has been sent to their address, subtracting those assets sent from that address in previous CardTransfer transactions (which creates a balance).  The public key which signs the blockchain transaction must match the address to which the assets were initially sent. 

**CardTransfers may be performed in batches**, where two arrays are provided: one of amounts and one of destination addresses.  The two arrays must be of equal length and the sum of the amounts must not exceed the balance of assets held by the address issuing the CardTransfer message.  As each address then corresponds to an amount, the amount to be transferred to each address is the amount within the amount array with the same index as the address in the address array. 

**Note: As the limit to the data which is attached to an XTO transaction is 1024 bytes, there is a maximum number of addresses to which assets may be reassigned per batch.  Large distributions may require several CardTransfer batch transactions.**
#### Issuance 
An Issuance transaction is a CardTransfer transaction which originates from the Dealer of the Deck from which Cards are to be transferred.  **All CardTransfer transactions originating from a Dealer are considered Issuance transactions, and are validated in accordance with the Issuance Mode of the Deck.**  As such, Dealers may not be recipients of CardTransfer transactions, as such assets will unable to be transferred again, and as such the assets sent to the address of a Dealer which issued the Deck are considered destroyed or "burnt" (see below).

**Note: As the number of addresses which may be included in a batch may not match the total intended distribution, it is not recommended that batching be used for Issuance transactions unless the receiving addresses are to be used for wider distribution.**
#### Burn
A Burn transaction is a CardTransfer transaction in which Cards are returned to the Dealer of the Deck, rendering those assets unspendable.
### Metaproof
### Claim
### Vote
## Application Consensus
### Register Dealer
### Spawn Deck
### Issue Cards
### Transfer Cards
### Burn Cards
### Issue Metaproof
### Claim Metaproof
#### On Chain
#### Off Chain
### Create Vote
### Cast Vote