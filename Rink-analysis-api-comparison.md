URL dApp risk evaluation:
Tested agains these urls (provided by blockaid team)
```[
	`'https://metamask-fix.pages.dev',`
	`'https://doc-opensea.com',`
	`'https://mantachain-network.org',`
	`'https://airdropmantanetwork.org',`
	`'https://ghostdag.site',`
	`'https://rewards-mantapacific.net',`
	`'https://overlordcoin.xyz',`
	`'https://zk-distributions.app',`
	`'https://reg-monad.com',`
	`'https://unstopable.domains',`
	`'https://manta-byj.pages.dev',`
	`'https://airdrop-mantanetworks.com',`
	`'https://realms-90n.pages.dev',`
	`'https://boype.bio',`
	`'https://playsipher.pages.dev',`
	`'https://yprideckt.com',`
	`'https://blurnftgroup.tech',`
	`'https://tamadoge.top',`
	`'https://registrar-renderfoundation.com',`
	`'https://migrate-dypius.pages.dev',`
	`'https://bellcoin.xyz',`
	`'https://bitcoinbridge.org',`
	`'https://clmtaiko.xyz',`
	`'http://airdrop.monta.network',`
	`'http://cusd.tech',`
	`'https://dfinity.cab',`
	`'https://blastl2-claim.org',`
	`'https://mantanetwork-chain.net',`
	`'https://soulbound-4p2.pages.dev',`
	`'http://coin-portals.web.app',`
	`'https://shwifeth.art',`
	`'https://submit-aave.com',`
	`'https://notcoin.gift',`
	`'https://injectiveve.com',`
	`'https://zurmarket-v1vercel.com',`
	`'https://tengria.xyz',`
	`'https://airdro# p-mamta.network',`
	`'https://spongevip.info',`
	`'https://zkfaer.io'`
]
```
Blockaid:
- if the dapp is not recognised it is being scanned
- 39/39 malicious
- also info if the url is web3 and/if malicous

Redefine:
- 26/39 HIGH
- 11/39 NO_ISSUES
- 2/39 MEDIUM

Blowfish
- 30/39 Free tier users cannot send us new domains to analyze. 
- 5/39 score 1
- 3/39 score 0.5
- 1/39 score 0

***

Simulate transactions:
Blockaid:
- very easy to use validation and simulation bulk of transactions
- provides data about
  - in and out tokens and their $value for all addresses
  - all contract addresses that are triggered with their names
  - basic humanization for movement of tokens
  - total usd diffs

Blowfish:
- simulation failed when passing data for a swap

***

Signed messages:
Blockaid:
- no
Redefine:
- Server errors
Blowfish:
- yes
