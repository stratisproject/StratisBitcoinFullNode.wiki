### Sidechain Consensus Rules
Sidechains are essentially blockchains that allow unlocking of predefined coins. The same concepts of a distributed consensus model apply in a sidechain.

The consensus rules of a sidechain can be 'adapted' to fit the purpose of the sidechain. The rules will be built into the consensus of the sidechain.

Some examples of possible rules are:
- Transfer between blockchains can have built-in limitations. For example '*up to a total of X amount are allowed to be transferred into the sidechain*'.
- Transfers can be time-locked (i.e. the pegging window will only be open between block N -> N+1000).
- Transfers can only come from predefined blockchains by hardcoding the genesis of allowed blockchains either in the genesis block of the sidechain or in the consensus rules (the later can be hard-forked to add more genesis chains) **note: we observe in a later section that this rule should always be enforced.**
- Transferred coins may have a different denominator (not necessarily a 1:1 scale but 1:N).

### Coin Distinction
In sidechains we make a distinction between native coins and transferred coins (we call them external coins). This is decided at the genesis block and enforced in the consensus rules.

**Native coins** are mined (or pre-mined) and cannot be transferred out to the parent chain. However, two sidechains that are both two-way peg can transfer native coins to each other.

**External coins** are created at the genesis block but are locked, and can only be unlocked when a proof is presented that some coins have been locked on another sidechain.  So at creation time, the sidechain needs to define which other sidechain coins are allowed to be transferred in.

### Examples
An example of a sidechain coins distribution:
The genesis block may have two outputs.
- An output of 30 million native coins (unlocked, pre-mined)
- An output of 50 million transferable coins (locked)
- Allow mining/staking of additional 20 million native coins.

### Mining/Staking
The processes of mining/staking are no different in sidechains.

It is possible to make a sidechain with only predefined external coins where mining or staking of native coins are not allowed. However, such a sidechains limits the options for block reward. In that scenario, miners will only collect transaction fees.

This might discourage miners and add to the risk of centralization of mining.
Some ways to overcome that:
- Sidechains that support merged mining for POW.
- In POS parentchain, validators that prove ownership of high-value outputs can be sidechain validators.
- Predefined validators with signing keys.

Additional options are described in the sidechain white paper (demurrage, time-shifted fees etc..)

It's very unlikely that in the Stratis ecosystem there will be sidechains without a native coin, most likely options will be sidechains with native and external coins. We'll refer to these sidechains as 'hybrid sidechains'.

### How Does It Work  
Transferring coins between a parentchain and a sidechain:
- On the parentchain (say Stratis)
   - A user creates a transaction that locks coins into a special output. This is called the *Withdraw Lock*.
   - The user then waits for that transaction to be buried under enough blocks. This is called the *Confirmation Period*.
   - The user can now create an SPV Proof.
- On the sidechain (say StratisS)
   - The user can then create a transaction to withdraw coins to the sidechain. This is called a *Withdraw Transaction*.
   - This transaction contains an SPV Proof and an input that spends the equivalent amount of coins (either 1:1 or 1:N, the denominator will be fixed in the sidechain consensus rules).
   - Then the user waits for that transaction to be buried under enough blocks before it can be spent. This is called the *Contest Period*.
   - The transaction can now be spent.
- To send coins back to the parentchain
   - The same process is repeated, starting from the sidechain.

### Outside World Events
POW is an important part in the processes of withdrawing coins to a sidechain. The withdraw transaction needs to provide an SPV Proof which contains, among other things, a proof that a certain amount of work was done on the parentchain. However, this can still be faked if a miner has enough hash power.

With POS systems there is no work and a sidechain can't verify the Withdraw Lock was in fact minted by a valid staking block, as the staking coins are not present in the sidechain.

This raises an issue: How can the sidechain verify an event outside the blockchain actually happened?

One solution is that a sidechain will track the Block Header chain of another sidechain, although this is not a desired scenario. Having chain tracking another chain adds complexity, and what about a multi sidechains scenario? This approach means every sidechain will have to track all other sidechains.

One of the bigger challenges in blockchain networks is representing events that happened outside of blockchain consensus.
Creating a block/transaction/smart-contract are events that are contained to the blockchain environment, all the nodes on the network must have the same outcome when validating this events.

A possible way of 'bringing' outside events to the blockchain (or proofs that an event happened) is using the miners as they extend the consensus history, and selfishly act in the best interest of the chain they are invested in.

To overcome this limitation of verifying SPV Proofs are not fake we propose to use a Stake Withdraw Proof by miners, which we'll described later.

### What Are SPV Proofs?
SPV proof (*simplified payment verification proof*)

According to the sidechain whitepaper, this is a proof that an action occurred on a Bitcoin-like proof-of-work blockchain. The POW is important because Stratis is a hybrid POW/POS, and the size of the SPV Proof depends on the fact that a blockchain is POW. To demonstrate an amount of POW a collection of block headers are added to the SPV Proof. The more headers added, the more work is demonstrated.
Stratis is a POS system and needs a slightly different way to demonstrate and verify the SPV Proof.

An SPV Proof contains all the necessary information to prove a transaction exists on a chain of headers.
The contents of an SPV Proof are the following:
- A list of block headers to demonstrate proof-of-work (this also demonstrates the Lock Transaction is buried under enough blocks)
- The Lock Transaction that was confirmed in one of the headers in the list (more precicely the UTXO)
- The coinbase trasnaction of the block that the Lock Transaction came from
- The genesis block hash of the sidechain that the withdraw is coming from
- The Merkle branch of the transaction
- The destination address on the sidechain

### Fraud Proof  
A fraud proof is essentially just another SPV proof with a longer chain showing more hash power was used than a previous SPV Proof.
Fraud Proofs are a way of invalidating fake SPV Proofs or invalidating a Withdraw Transaction that has been reorg'ed on the parent chain.
