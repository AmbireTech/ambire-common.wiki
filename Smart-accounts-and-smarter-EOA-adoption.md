# Motivation

This file serves as a helping point for supporting smart accounts and smarter EOAs fully. If you are a dapp developer and choose to support this list, you will enable support for all smart accounts, not only Ambire Wallet.  

# Accessing Ambire

* https://www.ambire.com/get-extension
* Code with access for the extension: 11b04ef80555

# EIP-6942: Full Smart Account Signature Support

EIP-6942 is an extension of EIP-1271, not a replacement!  
EIP-1271 is used to validate smart account signatures once the smart account is already deployed. But there's a small problem with this: many smart accounts prefer the counterfactual way of doing things - calculate the address of the user and allow him to deposit funds into his account before deployment. So the unpleasant predicament comes when the user goes to a dapp with an account that's not deployed and the dapp requests a signature validation. That signature validation fails and the user is left wondering what he got wrong.

EIP-6492 validates all kinds of signatures: 
* standard ECDSA EOA signatures for EOA accounts
* EIP-1271 signatures for deployed smart accounts
* EIP-6492 signatures for counterfactual smart accounts (not yet deployed)

Support:
* viem :heavy_check_mark: 
* thirdweb :heavy_check_mark: 
* ethers.js :x:

Using viem's `verifyMesage`, you get all the functionality above so you don't have to wonder how you are going to implement all of this.  
[Here are the docs](https://viem.sh/docs/actions/public/verifyMessage.html)

The EIP: https://eips.ethereum.org/EIPS/eip-6492  

# EIP-5792: Wallet Call API (transaction batching)

This EIP opens a communication between the dapp & the wallet that allows the dapp to easily send a batch of transaction to be executed atomically by the wallet. The wallet then responds back with an unique identifier the dapp can use to query the wallet back for the result. Finally, the dapp receives a transaction hash so it can query the blockchain by itself to confirm the result has been successful.  

Take a look at this beauty by the revoke.cash team in combination with a smart wallet:  
https://x.com/RevokeCash/status/1879536048080134265

A bunch of revokes happen in a single transaction.

Another example is Approve + Another action in the same transaction, presented by LiDo:  
https://x.com/AmbireWallet/status/1879904244062736580

Support:
* viem :heavy_check_mark: 
* thirdweb :heavy_check_mark: 
* ethers.js :x:

Again we recommend viem. Part of their team aslo contributed to the EIP itself

The EIP: https://eips.ethereum.org/EIPS/eip-5792

# Allowing Gas Abstraction 

Some apps check if account has native tokens for covering gas fees before building a transaction - this breaks the gas abstraction since user cannot proceed with the transaction. 

To enable smarter EOAs and smart account gas abstraction fully, app should not check this.

# EIP-2470 Singleton Factory

If you are a network developer and you are reading this: the singleton helps smart accounts to retain their address across chains.  
The singleton factory is a deployer that makes sure the smart contracts of the wallet are deployed with the same addresses, hence the wallet addresses of the users will also be the same. To deploy the singleton, a pre EIP-155 transaction has been signed (without chain id). Most chains automatically block replay unprotected transactions as they are unsafe. This one though is meant with good intentions and having the singleton on a chain will greatly increase the chances of wallet providers actually launching on the chain.

You can deploy the singleton in a few easy steps from here:  
https://eips.ethereum.org/EIPS/eip-2470

