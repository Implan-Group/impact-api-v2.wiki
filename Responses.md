# 📥 API Responses

Most endpoints will respond with either a single textual response or JSON data.
If an endpoint returns a different file format it will be specified.

---

## Response JSON Objects

If a Response comes back as JSON, definitions for what that response looks like will be included with the endpoints:

| Property | Type   | Details   |
| -------- | ------ | --------- |
| {name}   | {type} | {details} |

- **name**
	- The name of the Property.
	-  Whether `camelCase` or `PascalCase`, the parameter is expected to be declared exactly.
- **type**
	- The type of data stored in this Property.
	- These are the same types as in [[Requests#Request Parameters]] except that parameters will always be returned - even `null` values.
- **details**
	- Additional details about the value, such as links to other Wiki documents or examples.

---

## 🧾Examples

Example responses are included with most endpoints.

> [!WARNING]
> Example responses should only be used for reference; they are often only partial examples of fake data.