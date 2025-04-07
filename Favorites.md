The favorites feature brings to the Marketplace the capability of marking wearables as favorites.

# Marking a wearable as favorite

Marking a wearable as favorite consists in clicking on the bookmark icon over a wearable while browsing the Marketplace. Upon clicking it, the UI will prompt the user with a selection of favorites lists. The user has the option to either select where their favorited wearable will be stored or create a new list.

<p align="center">
<img src="https://github.com/user-attachments/assets/6a55574f-a867-4dc4-a826-040c605f3084" width="200px">
<img src="https://github.com/user-attachments/assets/76eebaae-14ba-48d8-98da-c64b5bcf4355" width="400px">
</p>

Favorited list can contain multiple wearables, which lets users organized and share them.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server
participant S as Snapshot
participant G as Marketplace Subsquid DB
participant FB as Favorites DB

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
  MS->>FB: Store the user's VP and add favorited item to the list
  MS-->>M: Ok
```

# Creating a favorites list

# Removing a favorites list

# Editing a favorites list