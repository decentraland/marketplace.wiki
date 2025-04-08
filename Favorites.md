The favorites feature brings to the Marketplace the capability of marking wearables as favorites.

# Marking a wearable as favorite

Marking a wearable as favorite consists in clicking on the bookmark icon over a wearable while browsing the Marketplace. Upon clicking it, the UI will prompt the user with a selection of favorites lists. The user has the option to either select where their favorited wearable will be stored or create a new list.

<p align="center">
<img src="https://github.com/user-attachments/assets/6a55574f-a867-4dc4-a826-040c605f3084" width="200px">
<img src="https://github.com/user-attachments/assets/76eebaae-14ba-48d8-98da-c64b5bcf4355" width="400px">
</p>

Favorited list can contain multiple wearables, which lets users organized and share them.

Once a user chooses a list where to store the favorited item, the Marketplace Server will handle its storage. The server first checks if the item exists in the blockchain and then asks the Snapshots server, the server that is used to compute the user's VP on the DAO sites, for the user VP and inserts or updates it in its database before inserting the favorited item in the chosen list. This last step is important, as it prevents inexistent items from being favorited and it stores the user's VP which will be later used to compute the total number of favorites an item has.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant S as Snapshot
participant G as Marketplace Subsquid DB
participant FD as Favorites DB

User->>M: Clicks on the favorites button on a wearable X
  M->>MS: Get user's favorites lists
  MS-->>M: Favorites lists
  M->>User: Choose a list
  User-->>M: List A
  M-->>MS: User picked the wearable X
  MS->>S: Get user's VP
  S-->>MS: 600 VP
  MS->>G: Does the item exist?
  G-->>MS: Yes
  MS->>FD: Store the user's VP and add favorited item to the list
  MS-->>M: Ok
```

# Fetching items with favorites

When fetching items from the marketplace server, the service will include alongside the items' information, the amount of "picks" or favorites that were done to the item. In order to prevent the system from being abused, the server will only count the favorites of users with enough VP. E.g: A wearable X was favorited by 5 users, 4 users go above the VP threshold and 1 doesn't, the item will be returned to the Marketplace with 4 favorites.

In order to show the users a count that reflects what they've favorited, when sending a signed request to the marketplace-server, the server will respond with a count including the favorite the user has, even if the user hasn't reached the VP threshold.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant G as Marketplace Subsquid DB
participant FB as Favorites DB

M->>MS: Get items
  MS->>G: Get blockchain items
  G-->>MS: Blockchain items
  MS->>FB: Get favorites for the items taking into consideration the VP threshold
  FB-->>MS: Favorites count
  MS->>MS: Enhance the items with favorites
  MS-->>M: Enhanced items
```

# Creating a favorites list
The feature allows users to create lists of favorited items. These lists are created with a name, a description and a privacy setting, which can be either public or private. Public lists can be shared so other users can see them.

<p align="center">
<img src="https://github.com/user-attachments/assets/f43ccae2-7b16-4389-b26c-62464592d46b" width="400px">
</p>

Sequence diagram:

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant FD as Favorites DB

User->>M: Create list
  M->>MS: Create list
  MS->>FD: Store new list
  FD-->>MS: New list stored
  MS-->>M: List created
```

# Removing a favorites list
Deleting a favorites list will remove the user's list and unfavorite all items that are only stored in the deleted list.

<p align="center">
<img src="https://github.com/user-attachments/assets/c7f7d878-f9f5-4201-a857-e8e7f11c6064" width="400px">
</p>

Sequence diagram:

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant FD as Favorites DB

User->>M: Delete list
  M->>MS: Delete list
  MS->>FD: Delete list
  FD-->>MS: List deleted
  MS-->>M: List deleted
```


# Editing a favorites list

# Browsing lists
Users are able to browse all the list they own by requesting them to the marketplace-server.

To provide users with a better experience, some of the wearables of each list will be fetched to show them in the preview.

<p align="center">
<img src="https://github.com/user-attachments/assets/fd09172d-bbe3-41e2-a176-8855b0a853ec" width="400px">
</p>

Sequence diagram:

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server

User->>M: View lists
  M->>MS: Get lists
  MS-->>M: Lists
  M->>MS: Get items for the list preview
  MS-->>M: Items
```