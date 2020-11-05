# Random
* _TODO: Check which random to use_

# Key Spec
* EC Curve25519 shoudl be used for keypairs

# Key Derivations
* For shared secrets a ECDH is used. Blake2 should be prerformed to generate a Key for further usage

# StreamChiper
* ChaCha20 should be used as Chiper 
* poly1305 should be used a MAC

# Nonce
* Packet Sequence number should be used as Nonce
* [Counters are fine according to RFC](https://crypto.stackexchange.com/questions/66799/does-chacha20-poly1305-need-random-nonce)

# Keys
* Server should have a Keypair with published public key for authentication
* Client should have a Identity Keypair
* Communications should use session based KeyPairs, after Identity of participants has been proven 
  * _TODO -- How does one validate a Keypair? (Signatures, challenge response, ....)_