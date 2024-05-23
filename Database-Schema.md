![schema](https://github.com/hazelcaling/agri-network/assets/131620501/f2e98bc6-5f6d-4b90-8a04-050ee5aeaf3a)


## Relationships:
* **User to ProductListings**: One to many, user (farmer) can have many product listings, each product listing belongs to only one user.
* **User to BuyerRequests**: One to many, user (buyer) can create many buyer requests, each request belongs to only one user.
* **User to Review**: Two One to many, reviewer/reviewee can have multiple multiple reviews.
* **User to FundingRequest**: One to many, user (farmer) can create multiple funding requests, each funding request belongs to only one user.
* **ProductListing to Images**: One to many, one product listing can have multiple images.
* **FundingRequest to Images**: One to many, one funding request can have multiple images.