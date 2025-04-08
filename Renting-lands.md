The land renting feature allows users which hold land to put their land or estates for rent, growing Decentraland's economy and giving opportunities to creators that want to deploy their creations to the Genesis City without paying for land.

# Listing a land for rent
Listing a land for rent is off-chain based. All listings are stored in a database through the [signatures-server](https://github.com/decentraland/signatures-server).

To rent a land there are two steps, which one will be done only once.
1. Allow the rentals contract to operate your land on your behalf.
2. Create the rental listing using the signatures-server.

# Browsing lands for rent
Browsing lands for rent is done through the [marketplace-server](https://github.com/decentraland/marketplace-server) by communicating with the  signatures-server which contains not only information about the listing but also information about the lands itself. As the information about the lands is in the graphs and the information about the listings is in a database (that is, two different sources), we're obligated to store the information required to satisfy the land filters in the singatures-server.

<p align="center">
<img src="https://github.com/user-attachments/assets/96c90200-e8b9-4bc3-b9d0-eada640f6b45" width="400px">
</p>
