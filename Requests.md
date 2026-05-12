# 📤 API Requests

> [!WARNING]
> **Requirements** -- all requests to `api.implan.com` must meet the following criteria or they will be rejected:
> - Use the [HTTPS](https://en.wikipedia.org/wiki/HTTPS) endpoint at https://api.implan.com
> - Have any text encoded in `utf-8`
> - Headers
> 	- `Authentication`
> 		- Must be a valid [JWT](https://en.wikipedia.org/wiki/JSON_Web_Token) token from [[Auth]] in the form `Bearer {token}`
> 	- `User-Agent`
> 		- Must be a valid [User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent) from a browser _or_ an identifier for your script/application.
> 	- `Content-Type`
> 		- Must be `application/json`


> [!NOTE]
> All request routes are **case-sensitive**!
> This means that `/aggregation-schemes/` and `/aggregation-Schemes/` are not the same.

---

## Parameters

Any Request parameters will be specified under the endpoint in a table:

| Parameter | Spec   | Type   | Details   |
| --------- | ------ | ------ | --------- |
| {name}    | {spec} | {type} | {details} |

- **name**
	- The name of the parameter.
	- Whether `camelCase` or `PascalCase`, the parameter is expected to be declared exactly.
- **spec**
	- Where this parameter is specified:
		- `route` - The Parameter is part of the route, such as `/api/v1/regions/{aggScheme}`.
		- `query` - The Parameter is a Query Parameter and is specified that way, such as /api/v1/regions?urid=123123123`.
		- `header` - The Parameter is passed as part of the Request Headers.
		- `body` - The data should be turned into `json` and passed in the body.
		- `form` - The data should be passed in as Form Data with a `Content-Type` of `application/x-www-form-urlencoded` or `multipart/form-data`.
- **type**
	- The type of data that belongs to this Parameter:
		- `int`: An integer value, usually positive. No decimal places are allowed.
			- _e.g.:_ `114740`, `23495874`, `-123`
		- `float`: A floating-point value, used for monetary and fractional amounts. Decimal places are allowed.
			- _e.g.:_ `1000.00`, `9243.2446`, `-13.203458534`
		- `str`: A [string](https://en.wikipedia.org/wiki/String_(computer_science) of textual data. These must be `utf-8` encoded and surrounded by quotation marks.
			- _e.g.:_ "North Carolina", "Example Project #24"
		- `json`: This is also a string, but specifically must be properly encoded json.
		- `guid`: A [guid | uuid](https://en.wikipedia.org/wiki/Universally_unique_identifier) in string form. Must be surrounded by quotation marks.
			- _e.g.:_ "b91b0025-7bb1-4046-a968-4c73190f23ea", "B980255B-6FA1-48DE-9172-11214EB9FEA7"
		- `bool`: A boolean value of `true` or `false`
		- `null`: Indicates the absence of a value
			- `null` is not zero!  
			![0 vs Null](images/0vsNull.png)
		- `date`: The data is a date and/or time value encoded as a `str`.
			- _e.g._ `"2025-08-12"` or `"2025-08-12T14:19:51"`
		- `array`: The data is an array or list of other values.
			- These might be simple values, like an array of ints: `[1, 4, 7, 13]`
			- Or they might be more complex structures that have their own definitions.
	- If a value is optional (not required to be specified), the `type` will also be annotated with a question mark (❔). 
		- These values have defaults specified internally.
		- To specify that the default should be used, pass `null`.
		- _e.g.:_ A Parameter marked as int❔ could have a value of `147`, `0`, or `null`.
- **details**
	- Additional details about the value, such as links to other Wiki documents or examples.