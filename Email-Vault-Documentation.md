## A/M
V1 account's data is currently stored in our `identities` collection. Each document has a `meta` property that stores data about the user's email. Our main goal is to move all email-related data outside of the `identities` collection into `emailVaults`
The initial idea is outlined [here](https://github.com/AmbireTech/relayer/issues/445) but is not up-to-date and some parts are deprecated

## Relayer
### DB structure
#### Email Vault
Each **Email Vault _(EV)_** stores an **email address** and a **list of secrets** related to all accounts (to be determined if initial version will support multiple or just one) associated with that email address. (Currently we support only one identity per email) 
These **secrets** can be:
 - **recoveryKey** 
This contains 1) the key that will be used for account recovery and 2) half of a mnemonic for it's private key (the other half is the same for everyone). Every EV should contain a recoveryKey. 

```
RecoveryKey {
key: string // signer key for the identity
value: string // half of the mnemonic for the private key + the email
type: "recoveryKey"
}
```
 - **keyStore**
This contains 1) secret data that can be used to decrypt a device's keyStore and 2) keystore's id that is device specific. This is used in case of forgotten device password. Each used device might result in storing a 'keyStore' secret in the EV of the email. If the user has not logged the identity on any device or has decided not to enable the device's keystore recovery there will not be any records of type **keyStore** in the EV for the email.
```
KeystoreSecret {
key: string // the device keyStore Id
value: string // piece of secret data that can be used to decrypt a specific device's keystore
type: "recoveryKey"
}
```

### Operations and syncing keys
When a user wants to sync key with another device via the relayer they should create an `Operation` via the `/operation/:email/:magicLinkKey` route. All operations are stored in redis with TTL 900 (15 minutes). Operations are retrieved via `/emailVaultInfo/:email/:magicLinkKey` route. Diagrams listed in [Routes](#routes)

## Authentication
We have decided to use two types of keys for user authentication and authorization - **Magic keys** and **session keys**
 - **Magic keys** are requested via simple GET request from the FE. After making such request, the relayer sends confirmation email with magic link. After clicking the link, the magiclink key is market as approved for limited time (3 minutes) and the EV creation in complete. Having a verified magiclink key grant's access to all EV routes in the relayer.
- **session keys** practically don't expire and are used for getting data and executing less critical actions on the relayer for the EV.

## Routes
### Used for authorization
Requests magic link key for email with no EV. Sends confirmation email with magic link

GET `/requestKey/:email`

![confirmEmail](https://github.com/AmbireTech/ambire-common/assets/47782945/875e4d25-4caf-4442-94ee-b3a30763e93e)

This IS the magic link. The secret part is in the last parameter. This is sent to you email inbox. Once accesses the relayer marks `magicLinkKey` as confirmed. The same key was returned after GETing the previous route.

GET `/confirmationKey/:email/:magicLinkKey/:emailSecret`

Request **session key** that doesnt expire with the confirmed **magicLinkKey**

GET `/getSessionKey/:email/:magicLinkKey`

### Require authentication
Get info about account. Returns more complicated data structure

GET `/emailVaultInfo/:email/:magicLinkKey`

This route is used for key syncing. User should pass **operations** array of **Operation** objects

POST `/operation/:email/:magicLinkKey` { operations }

```
Operation {
  id?: string // new requests have no id. The relayer will pick an id if the magicLink is confirmed
  requestType: string  // could be anything, will be 'sync store' for syncing keystore
  requester: string // the keystoreId. Acts as a keystore public key for asymmetric encryption of the identity keys.  
  key: string // the address to which we want the private key. 
  value?: string // this is returned by the holdder of the private key
}
```

If A is primary device and B is a second device that wants to sync keystores, the requests will go like this

B POST -> relayer 

```
{
  requestType: 'sync store'
  requester: <keystoreBPublicKey> 
  key: <signersAddress>
}
```
and the relayer returns the approved operation Id

Later device A sends

```
{
  id: <operationId>
  requestType: 'sync store'
  requester: <keystoreBPublicKey>   
  key: <signersAddress>
  value?: <the requested private key to the identity's signer's key, encrypted with keystoreBPublicKey>
}
```

And then B gets this info and imports the key, decrypting it with its keystore's private key

![syncingKeys](https://github.com/AmbireTech/ambire-common/assets/47782945/de4e2340-3fea-4be2-a1e2-805c97e0b04e)

GET `/getRecoveryKey/:email/:magicLinkKey`

Get the recovery key for the corresponding email identity.

QUESTION we have three courses of action for the recovery key and number of identities per email
- one recoveryKey one identity per email (currently working)
- one recoveryKey multiple identities per email (not sure if changes are required)
- multiple recoveryKey for each identity (requires changes to the structure)

GET `/addKeyStoreSecret/:email/:magicLinkKey`

Used for keystore recovery. Every keystore can be unlocked with password OR keystore secret that has been backed up on the relayer via this route.

GET `/retrieveKeyStoreSecret/:email/:uid/:magicLinkKey`

Get the secret for keystore with keystoreId = uid

## Controller (ambire-common)

### State of the contoller

```
internal email vault states {
    email: { [email: string]: EmailVaultData }
    criticalError?: Error
    errors?: Error[]
}
```
Also has: 
- `currentState` which is `Loading`, `WaitingEmailConfirmation` or `Ready`
- `banners: Banner[]`

```
EmailVaultData {
  recoveryKey: string
  email: string
  availableAccounts: { [addr: string]: EmailVaultAccountInfo }
  availableSecrets: { [key: string]: EmailVaultSecret }
  operations: Operation[]
}
```
```
EmailVaultAccountInfo {
  addr: AccountId
  associatedKeys: string[]
  creation: AccountCreation | null
}
```
```
EmailVaultSecret {
  key: string
  value?: string
  type: SecretType
}
```
### External methods and how they access relayer data
#### `getEmailVaultInfo`

LOGIN/REGISTER ON NEW DEVICE:
 - sends request for magic link
 - starts polling the relayer for EV info until magic link is confirmed via email inbox
 - once confimed the EV info is retrieve and its accounts are view only

#### `uploadKeyStoreSecret`
- creates new random keystore secret and adds it to the keystore
- uploads [new keystoreSecret, device keystoreId] to the relayer

#### `recoverKeyStore`
- requests the keystore secret from the relayer by providing its keystoreId
- decripts its keystore (should also ask the user for new password, but that should be FE logic)


#### `requestKeysSync`
when an email account is loaded as view only after login on new device, there are no private keys for it's signers. This method initiates the syncing of keys.
- sends operation `{requestType: 'requestKeySync',requester: keyStoreUid,key}` to the relayer
- starts polling untill the requests is fulfilled  (in the mean time the user goes to his/her other device to approve the sync)
- imports the key via `this.#keyStore.importKeyWithPublicKeyEncryption(op.value.privateKey, op.value.label)` 

NOTE: we do not need to pass the public key with which the `op.value.privateKey` has been encrypted because the keystore is not expected to be able to decrypt with anything else.

#### `fulfillSyncRequests`
We are assuming at least one device other than requesting device will have the app/exension open. This device will request EV info from the relayer and if there are operations with type 'sync store' in it this method should be called to do the syncing. 
This method does this for every such operation:
 - looks for the requested key to sync in its keystore
 - if available export it from the keystore encrypted with the `opration.requester` (the other devices keystoreId) using `this.#keyStore.exportKeyWithPublicKeyEncryption(op.key,op.requester)`.
 - add a value property to the operation that is equal to `{label, privateKey: encryptedPrivateKey}`
 - return all operations to the relayer. The ones this device can fulfill (for the keys its keystore has) also should have a value property. 
 
## Integration in the extension/app
Some of these methods would require a valid magicLink key that is stored initernaly in the controller and is not exposed to the FE. If the magiclink key has expired the controller's state will have perperty `.currentState = WaitingEmailConfirmation` which should prompt the user  to check their email inbox and click the sent magic link.
If the currentState is `Loading` normal loading should be displayed
If `Ready` all good.

### login/register with email

call `controller.getEmailVaultInfo` 
This will add all data associated with the email in the controller state. This method should be called once in a while for updating the local state.

### keystore backup

call `controller.uploadKeyStoreSecret`

This will generate new keystore secret and send it to the relayer.
Will most likely be triggered only on login/register if the user has ticked the checkbox.

### keystore recovery

call `controller.recoverKeyStore`

Should decrypt the keystore if the secret is available in the relayer. The FE should prompt the user for new password.

### to sync email's accounts signer keys

call `controller.requestKeysSync` 
This will start polling until a device with the keys has  fulfilled the request
NOTE: maybe we should add a new possible state to the controller for `WaitingKeystoreSync` to the already available `Loading`, `WaitingEmailConfirmation` and `Ready`


### to fulfill a sync request
call `controller.fulfillSyncRequests`
Should be called after a user has clicked a banner for syncing 
We are checking if there are sync requests on every `controller.toJSON()`, which triggeres the get for the banners, checking unsynced operations. 