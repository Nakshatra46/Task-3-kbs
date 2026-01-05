#Simple Blockchain in Python

This project shows how a basic blockchain works.

#Block Structure
Each block stores:
 Index number
 Time it was created
 Data
 Previous block hash
 Its own hash
 Nonce (used for mining)

# Validation
 The blockchain checks if block hashes are correct.
 It also checks if blocks are linked properly.
 If any data is changed, the chain becomes invalid.

# Proof-of-Work
 Mining changes the nonce until the hash starts with "00".
 This makes it harder to change blocks.
