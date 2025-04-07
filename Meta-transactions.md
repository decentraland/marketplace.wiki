# Meta transactions

## Performing a meta transaction
Meta transactions are our way of covering the costs of performing a transaction in Polygon. We already have a [documentation page](https://docs.decentraland.org/player/blockchain-integration/transactions-in-polygon/) about what's being covered or not, but this page aims to provide more technical information on how it's done.

In the Marketplace and in other dApps, a transaction starts with calling the [sendTransaction](https://github.com/decentraland/decentraland-dapps/blob/6b5ad8c26d315865ae8c7bd4c71545576ea0f864/src/modules/wallet/utils/sendTransaction.ts#L48) method, which if the user is not connected to the chain where the transaction needs to be performed, it will call the [sendMetaTransaction](https://github.com/decentraland/decentraland-transactions/blob/a06941f34d0937e190c93eab7dbed63658b18678/src/sendMetaTransaction.ts#L31) method. This method is in charge of sending the transaction to the [transactions-server](https://github.com/decentraland/transactions-server) which will relay the transaction to the blockchain using a Relayer Service.

A contract must comply with our [meta-transactions interface](https://github.com/decentraland/wearables-contracts/blob/91e936526b98f0ac045960507730192121be25ef/contracts/commons/NativeMetaTransaction.sol#L29) to be able to use the feature.

```mermaid
sequenceDiagram
actor User
participant D as Decentraland dApp
participant T as Transactions Server
participant R as Relayer Service
participant B as Blockchain

User->>D: Purchase a wearable
  D->>User: Request signing the transaction data
  User-->>D: Transaction data signed
  D->>T: Sends the transaction data
  T->>R: Relays the signed transaction data
  R->>B: Executes the transaction
  B-->>R: Returns the transaction information
  R-->>T: Returns the transaction information
  T-->>D: Returns the transaction hash
```

Meta transactions can fail because of different cases, the two most common being:
1. The gas is too expensive at the moment, so the transactions-server will deny it.
2. The transaction will revert, so the transactions-server emulation detects it and denies the transaction.

Whenever a meta transaction fails, a toast will be shown, telling the user to switch networks to perform the transaction in the native chain.

## Signing meta transactions

The [sendMetaTransaction](https://github.com/decentraland/decentraland-transactions/blob/a06941f34d0937e190c93eab7dbed63658b18678/src/sendMetaTransaction.ts#L31) we mentioned before uses the [EIP-712](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-712.md) to craft the data that is going to be used in a meta transaction. It does it automatically, specially if the transaction is done using the [sendTransaction](https://github.com/decentraland/decentraland-dapps/blob/6b5ad8c26d315865ae8c7bd4c71545576ea0f864/src/modules/wallet/utils/sendTransaction.ts#L48) method.

In order to comply with the `EIP-712`, the sendMetaTransaction method requests the user to [sign](https://github.com/decentraland/decentraland-transactions/blob/64949692e35f08ce5311c86257de82c48bd05981/src/sendMetaTransaction.ts#L126) the following data:

* `domain`: consist in:
* * `name`: the user readable name of signing domain, i.e. the name of the DApp, Smart Contract or the protocol.
* * `version`: the current major version of the signing domain. Signatures from different versions are not compatible.
* * `verifyingContract`: the address of the contract that will verify the signature. The user-agent may do contract specific phishing prevention.
* * `salt`: We use the chainId here as it is not a required parameter. This allow allow us sending meta transactions by staying in different EMV networks giving a better UX to users.

* `message`: consist in:
* * `from`: signer of the meta transaction.
* * `nonce`: nonce of the signer in the recipient contract.
* * `data`: same as if you are sending a normal transaction.

