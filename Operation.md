# Node
An Infiniti node requires a running cryptocurrency protocol client and access to the RPC ports.  While the core client is used for block ordering, blockchain transaction consensus validation, and historical data, the Infiniti client also connects to the cryptocurrency peer to peer network directly in order to monitor the mempool and issue transactions.  The node will initially connect to the local client but will then continue to aggressively spider the P2P network.  Infiniti nodes do not accept incoming cryptocurrency P2P network connections.
## Messages
Infiniti messages contained in valid cryptocurrency blocks are validated against Infiniti protocol consensus rules and updated in real time with the blockchain from the core client. An Infiniti protocol message is a standard XTO transaction which contains four specific elements:
- A minimum 0.001XTO fee
  - In the case of a [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards) transfer transaction, the fee must be at least 0.001XTO plus that which is the minimum fee indicated by the [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck)
- A 0XTO value of the transaction, itself
- A populated data field containing a properly formatted protobuf encoded Infiniti protocol message.
- A transaction output containing an OP_RETURN command with a specific 16-byte payload

The timestamp of any Infiniti message is the timestamp of the blockchain transaction containing the message.
### OP_RETURN key
An Infiniti transaction is signified by an OP_RETURN transaction with a specific 16-byte payload.
```sh
OP_RETURN_KEY = 0xd6901b0cbe0f48420fc5814866b7c3de8d08c4e721a7afc655d5b5a0f8534f23
```
This OP_RETURN payload indicates to Infiniti clients that the information contained in the transaction data field is an Infiniti message.
## Data Storage
All Infiniti messages are stored on disk via a RocksDB key value store and indexed by UUID.
## RESTful API
Each Infiniti node creates an HTTP webserver to provide a RESTful API wrapper for the Infiniti protocol. This API features all of the RPC commands of the core client, as well as those commands necessary for Infiniti specific operations such as key, wallet, and [Card](https://github.com/bryceweiner/Infiniti/wiki/Cards), [Deck](https://github.com/bryceweiner/Infiniti/wiki/The-Deck), Voting, and [Metaproof](https://github.com/bryceweiner/Infiniti/wiki/Metaproof) management.  In this way, the Infiniti node provides a complete wrapper for the blockchain layer adding a level of usability and flexibility required for consumer applications without constant revisions to the underlying cryptocurrency client software.  
