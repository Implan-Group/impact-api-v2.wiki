#  Authorization

All requests to IMPLAN's APIs must contain authorization information or a `403 Unauthorized` will be returned. The only exception to this rule is the auth endpoint (below).

Include this information as a [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) in each Request's Headers in the form:
- Key: `Authorization`
- Value: `Bearer XXXXX`

---

# Authentication

In order to get a [JWT](https://en.wikipedia.org/wiki/JSON_Web_Token) for the API, you must first authenticate.



Send a `POST` request to `{{baseUrl}}/api/auth` with the following JSON body:
```json
{
	"username": "your_implan_username",
	"password": "your_implan_password"
}
```

If valid, a `200 OK` will be returned with the full JWT (including the `Bearer` prefix) in its Content.

> [!CAUTION]
> The bearer token is valid for 24 hours after being requested.  
> You are expected to cache this token for re-use, as requesting too many tokens in too short a time will result in `429 Too Many Requests` or `503 Service Unavailable` responses.  
> Continued authentication attempts beyond this point can result in temporary API bans and/or additional costs.

### Example Response
> ```
> Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzZXNzaW9uTGlmZXRpbWUiOjAsImlkbGVTZXNzaW9uTGlmZXRpbWUiOjAsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2VtYWlsYWRkcmVzcyI6ImZha2UudXNlckBleGFtcGxlLmNvbSIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL2dpdmVubmFtZSI6IkZha2UiLCJodHRwOi8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9zdXJuYW1lIjoiVXNlciIsImlzcyI6Imh0dHBzOi8vYXBwLmltcGxhbi5jb20vIiwic3ViIjoiYXV0aDB8ZGVhZGJlZWZjYWZlIiwiYXVkIjpbImh0dHBzOi8vc2VydmljZXMuaW1wbGFuLmNvbSJdLCJpYXQiOjE3NTUwMDAwMDAsImV4cCI6MTc1NTAwMDAwMCwic2NvcGUiOiJDb25ncmF0cywgeW91IGZvdW5kIG15IGVhc3RlciBlZ2chIiwiYXpwIjoiV2hhenAgd2l0aCB5b3U_In0.CPjOYKWrUee-x4rntlXsDRzZ_4JW3OcsrwdnH8x8s18
> ```



---

# `POST /api/v1/user/logout`

Posting to this endpoint will cause the current User (determined by the Bearer Token) to be logged out of the Impact API.
When different features are granted to an Implan User account (like gaining access to more regions), those changes will not take effect until a user logs out and then back in.
For IMPLAN cloud, this is possible through the UI, but for Impact API you need to use this logout endpoint, and then re-authenticate.