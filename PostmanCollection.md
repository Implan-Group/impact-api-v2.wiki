# 📫[Postman](https://www.postman.com/) Collection

A [Postman Collection](https://learning.postman.com/docs/collections/collections-overview) is provided [Here](https://github.com/Implan-Group/impact-api-v2/blob/main/Impact%20Api%20v2.postman_collection.json) that contains all of the endpoints listed in this wiki.

---

## Authorization
The collection comes preconfigured for JWT Bearer Authorization (see the Collection's Scripts tab, Pre-request).  

In order to use this script, the selected [Postman Environment](https://learning.postman.com/docs/sending-requests/variables/managing-environments) must contain a few variables:

| Variable      | Value                       | Notes                                                         |
| ------------- | --------------------------- | ------------------------------------------------------------- |
| `baseUrl`     | https://api.implan.com      | This is the root url for all IMPLAN API requests.             |
| `tokenUrl`    | https://api.implan.com/auth | This is the url used for all [[Auth]] requests.               |
| `username`    | **{IMPLAN_USERNAME}**       | This is the same Username you use to login to IMPLAN Cloud.   |
| `password`    | **{IMPLAN_PASSWORD}**       | This is the same Password you use to login to IMPLAN Cloud.   |
| `bearerToken` | *leave blank*               | When the JWT is automatically fetched it will be stored here. |

You may want to set `username`, `password`, and `bearerToken` as _sensitive._

Once you have set up this Environment, all requests from this collection will automatically retrieve a new JWT whenever the old one is missing or expired and then cache that token for re-use.