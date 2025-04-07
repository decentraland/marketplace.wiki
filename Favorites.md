The favorites feature brings to the Marketplace the capability of marking wearables as favorites.

# Marking a wearable as favorite

<img src="https://github.com/user-attachments/assets/6a55574f-a867-4dc4-a826-040c605f3084" width="200px">
<img src="https://github.com/user-attachments/assets/76eebaae-14ba-48d8-98da-c64b5bcf4355" width="400px">

Favorited wearables are added to a favorites list, which can contain multiple wearables, letting the users organize them.

```mermaid
sequenceDiagram
actor User
participant M as Marketplace
participant MS as Marketplace Server

User->>M: Clicks on the favorites button on a wearable X
  M->>MS: Get user's favorites lists
  MS-->>M: Favorites lists
  M->>User: Choose a list
  U-->>M: List A
  M-->>MS: User picked the wearable X
  MS->>M: Ok
```

# Creating a favorites list

# Removing a favorites list

# Editing a favorites list