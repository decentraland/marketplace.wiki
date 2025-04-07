Meta transactions are our way of covering the costs of performing a transaction in Polygon. We already have a [documentation page](https://docs.decentraland.org/player/blockchain-integration/transactions-in-polygon/) about what's being covered or not, but this page aims to provide more technical information on how it's done.

In the Marketplace and in other dApps, a transaction starts with calling the [sendTransaction](https://github.com/decentraland/decentraland-dapps/blob/6b5ad8c26d315865ae8c7bd4c71545576ea0f864/src/modules/wallet/utils/sendTransaction.ts#L48) method, which if the user is not connected to the chain where the transaction needs to be performed, it will call the [sendMetaTransaction](https://github.com/decentraland/decentraland-transactions/blob/a06941f34d0937e190c93eab7dbed63658b18678/src/sendMetaTransaction.ts#L31) method. This method is in charge of sending the transaction to the [transactions-server](https://github.com/decentraland/transactions-server) which will relay the transaction to the blockchain using a Relayer Service.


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
