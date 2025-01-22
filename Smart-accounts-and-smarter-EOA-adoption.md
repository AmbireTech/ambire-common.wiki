# Motivation

This file serves as a helping point for supporting smart accounts and smarter EOAs fully. If you are a dapp developer and choose to support this list, you will enable support for all smart accounts, not only Ambire Wallet.  

# Accessing Ambire

Code with access for the extension: 11b04ef80555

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


