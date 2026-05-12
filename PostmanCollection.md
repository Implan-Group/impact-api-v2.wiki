# [Postman](https://www.postman.com/) Collection

A [Postman Collection](https://learning.postman.com/docs/collections/collections-overview) is provided [Here](https://github.com/Implan-Group/impact-api-v2/Impact Api v2.postman_collection.json) that contains all of the endpoints listed in this wiki.

---

## Authorization
The collection comes preconfigured for JWT Bearer Authorization (see the Collection's Scripts tab, Pre-request).  

In order to use this script, the selected [Postman Environment](https://learning.postman.com/docs/sending-requests/variables/managing-environments) must contain a few variables:

| Variable      | Value                                | Notes                                                     |
| ------------- | ------------------------------------ | --------------------------------------------------------- |
| `baseUrl`     | https://api.implan.com               | This is the root url for all IMPLAN API requests.         |
| `tokenUrl`    | https://api.implan.com/auth          | This is the url used for all [[Auth]] requests. |
| `username`    | **Insert your IMPLAN username here** |                                                           |
| `password`    | **Insert your IMPLAN password here** |                                                           |
| `bearerToken` | *(Leave this blank)*                 |                                                           |
