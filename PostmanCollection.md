# [Postman](https://www.postman.com/) Collection

The Postman collection is named `Impact Api v2.postman_collection.json` and is located in the root of the [GitHub Repository](https://github.com/Implan-Group/impact-api-v2).

## Authorization
The Postman collection comes preconfigured for JWT Bearer Authorization.  
Simply create a Postman environment with the correct variables (see below) and the Collection's Pre-request Script will automatically fetch and refresh the token.

### Environments

Add an Impact Api v2 Environment in Postman with the following information:

| Variable      | Value                                |
| ------------- | ------------------------------------ |
| `baseUrl`     | https://api.implan.com               |
| `tokenUrl`    | https://api.implan.com/auth          |
| `username`    | **Insert your IMPLAN username here** |
| `password`    | **Insert your IMPLAN password here** |
| `bearerToken` | *(Leave this blank)*                 |
