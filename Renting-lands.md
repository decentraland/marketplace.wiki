The land renting feature allows users which hold land to put their land or estates for rent, growing Decentraland's economy and giving opportunities to creators that want to deploy their creations to the Genesis City without paying for land. How rentals work is also described in the [ADR-172](https://github.com/decentraland/adr/blob/1861fff534be2f5aac59ea1e90738647885582ee/content/ADR-172-rentals.md).

# Listing a land for rent
Listing a land for rent is off-chain based. All listings are stored in a database through the [signatures-server](https://github.com/decentraland/signatures-server).

<p align="center">
<img src="https://github.com/user-attachments/assets/623630f5-f2dd-4523-aed7-d13f489e4267" width="350px">
</p>

There are two steps to list a land for rent rent, which one will be done only once.
1. Allow the [rentals contract](https://github.com/decentraland/rentals-contract) to operate your land on your behalf.
2. Create the rental listing using the `signatures-server`.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant SS as Signatures Server

User->>M: List land for rent
  M->>SS: Create new listing for land
  SS-->>M: Listing created
```

# Browsing lands for rent
Browsing lands for rent is done through the [marketplace-server](https://github.com/decentraland/marketplace-server) by communicating with the  signatures-server which contains not only information about the listing but also information about the lands itself

As the information about the lands is in the graphs and the information about the listings is in a database (that is, two different sources), we're obligated to store the information required to satisfy the land filters in the `singatures-server`. This last argument is the reason why to search by land listed for rent, there's the need to specifically select `Available for rent` in the site.

<p align="center">
<img src="https://github.com/user-attachments/assets/96c90200-e8b9-4bc3-b9d0-eada640f6b45" width="700px">
</p>

The `signatures-server` periodically updates the information about the land by using a cron job which retrieves the data from the graph.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant SS as Signatures Server
participant SQ as Subsquid DB

User->>M: Browse the rented lands
  M->>MS: Get lands for rent
  MS->>SS: Get lands for rent
  SS-->>MS: Lands for rent
  MS->>SQ: Get the lands for the land for rent
  SQ-->>MS: Lands
  MS->>M: Lands for rent
```

# Renting a land
The land renting process, as most of the actions that use the blockchain in the Marketplace, has two steps, in which the first one must be done at least once:
1. Allows the Rentals contract to operate MANA on your behalf, to deduct the MANA you're paying to rent the land.
2. Executes the listing in the blockchain, allowing the user to operate it.

<p align="center">
<img src="https://github.com/user-attachments/assets/03c95476-d97d-4bfd-8597-476bae13d481" width="700px">
</p>

Once the transaction to perform the rent is sent, two things will happen depending on if the owner of the land has or not the land on their possession. If the owner has the land on their possession, the Rentals contract will change the ownership of the land to itself and then give operator rights to the tenant. If the rental contract is on possession of the land, due to a previous rental, the process will be the same, with the difference of the change of ownership of the land.

> The owner of the land will be set as the Rentals contract in the blockchain which will result in the graphs showing the Rentals contract as the owner.


```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant SS as Signatures Server
participant LC as Lands Contract
participant RC as Rentals Contract

User->>M: Rent land
  M->>SS: Get listing data
  SS-->>M: Listing data
  M->>User: Accept land rental
  User-->>M: Signed transaction
  M->>RC: Execute rental
  RC->>LC: Change ownership to the Rentals Contract
  LC-->>RC: Ok
  RC-->M: Ok
  loop Every 5 seconds
    M->>SS: Refresh rental status
    alt Has changed
      MS-->>M: Yes, exit loop
    else Has not changed
      MS-->>M: No, continue asking
    end
  end
```

# Repossessing a rented land
Once a rental period ends, the land **will keep being on the control of the tenant until the lessor reclaims the land back**. This is an important detail, as the user won't be able to transfer or operate the land until they reclaim it.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant LC as Lands Contract
participant RC as Rentals Contract

User->>M: Claim land back
  M->>User: Accept claim land back transaction
  User-->>M: Signed transaction
  M->>RC: Claim land back
  RC->>LC: Change ownership to the real owner
  LC-->>RC: Ok
  RC-->M: Ok
  loop Every 5 seconds
    M->>MS: Has the ownership changed?
    alt Has changed
      MS-->>M: Yes, exit loop
    else Has not changed
      MS-->>M: No, continue asking
    end
  end
```

# Editing or removing a listing
Editing or removing a listing implies making a contract call which increases a nonce on chain, associated with the rented land. This will void any listings previously listed due to the contract checking the value of the nonce to be lower than the one in its state for each asset.

<p align="center">
<img src="https://github.com/user-attachments/assets/77a78571-216c-424f-976c-1ea489e6687a" width="350px">
</p>


```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant SS as Signatures Server
participant RC as Rentals Contract

User->>M: Remove listing
  M->>User: Accept listing removal
  User-->>M: Signed transaction
  M->>RC: Increase asset nonce
  RC-->M: Ok
  loop Every 5 seconds
    M->>SS: Refresh rental status
    alt Has changed
      MS-->>M: Yes, exit loop
    else Has not changed
      MS-->>M: No, continue asking
    end
  end