# 📥 API Responses

Most endpoints will return their response a `utf-8`-encoded `json`.

---

## Response Objects

All response Objects will have definitions in this document, look for the🖽 emoji. These definitions will be in a table:

| Property | Type   | Details   |
| -------- | ------ | --------- |
| {name}   | {type} | {details} |

- **name**
	- The name of the Property.
	-  Whether `camelCase` or `PascalCase`, the parameter is expected to be declared exactly.
- **type**
	- The type of data stored in this Property.
	- These are the same types as in [[Requests#Parameters]] except that all will be returned -- none are optional.
- **details**
	- Additional details about the value, such as links to other Wiki documents or examples.

---

## 🧾Examples

Example responses are included with most endpoints.

> [!WARNING]
> Example responses should only be used for reference; they are often only partial examples of fake data.