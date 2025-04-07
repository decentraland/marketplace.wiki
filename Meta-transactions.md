Meta transactions are our way of covering the costs of performing a transaction in Polygon. We already have a [documentation page](https://docs.decentraland.org/player/blockchain-integration/transactions-in-polygon/) about what's being covered or not, but this page aims to provide more technical information on how it's done.

In the Marketplace and in other UIs, a transaction starts with calling the [sendTransaction](https://github.com/decentraland/decentraland-dapps/blob/6b5ad8c26d315865ae8c7bd4c71545576ea0f864/src/modules/wallet/utils/sendTransaction.ts#L48) method, which if the user is not connected to the chain where the transaction must be performed, it will call the [sendMetaTransaction](https://github.com/decentraland/decentraland-transactions/blob/a06941f34d0937e190c93eab7dbed63658b18678/src/sendMetaTransaction.ts#L31) method. 


```mermaid
sequenceDiagram
actor User
participant C as Decentraland Client
participant R as Realm Provider
participant WS as WebSocket Connector
User->>C: log in
C->>R: get realm /main/about
R-->>C: realm { comms: adapter: ... }
critical Handshake
	C->>WS: Start Handshake: Authenticate /ws challenge Request
	WS-->>C: challengeResponse: messageToSign
	C->>WS: signedChallenge  
	WS->>WS: validateSignature 
	WS-->>C: Welcome
end	
```