Message declaration: https://github.com/bryceweiner/Infiniti/blob/master/infiniti/protocol/protobuf/ip_metaproof.proto

The Infiniti protocol introduces the concept of metaproofs, which are user-created consensus proofs based upon blockchain data.  In order to validate a metaproof, a feature intrinsic to blockchain technology is supplied as evidence: a message signed by a public key pair.  As each transaction is committed to the blockchain, the sending and receiving addresses are exposed.  This metadata provides the basis for time and amount based proofs, so long as the original private keys are retained to provide a signed message, which supplies the requisite evidence of identity to gain whatever benefits of claiming the proof.  Claims may be made “on chain” through a Claim transaction or “off chain” via a QR code interface which supplies evidence to satisfy proofs in real time.  On chain Claims are only necessary for distributed applications where the evidence which satisfies a metaproof is contained across multiple addresses.

Those addresses which satisfy a metaproof and the metaproofs which they satisfy are then known to all network participants without the need to claim them or have awards issued.  A metaproof is identified when it is created by a RFC4122 UUID.  The types of metaproof available are:
- NONE – A proof that cannot be claimed
- CUSTOM – Requires a custom client implementation
- BURN – The address claiming the proof must have burned cards at the target address
- AMOUNT – A number of cards or XTO tokens
- TIMEPERIOD – Must include a non-zero starting block, and ending block of -1 is infinite
- PROOF – Must indicate the UUIDs of proofs that has been satisfied and claimed

Of particular note is the PROOF metaproof, which must contain a non-zero item list of UUIDs of proofs which must have been satisfied by the same or multiple addresses. For PROOF metaproofs, a Claim transaction must be made which links all related addresses which satisfy the listed metaproofs together in a single reference point.  A Claim transaction contains:
- The UUID of the PROOF metaproof being claimed
- A list of signatures of the addresses which satisfy the list of proofs

Should all of the listed addresses satisfy the listed metaproofs, the Claim is considered valid and all network participants are able to verify the claim against the address which submitted the Claim transaction.  This provides the ability to create complex structures of metaproofs which require multiple addresses and/or transactions, but allow the user complete control in exposing their identity by linking the addresses and transactions involved in satisfying a metaproof.

**Note: As metaproofs are constrained to individual addresses, each wallet retains value in the metaproofs it satisfies… even if it currently contains no XTO tokens or Infiniti assets.**
