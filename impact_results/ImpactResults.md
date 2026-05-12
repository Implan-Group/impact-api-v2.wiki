# Impact Results

Once you have a valid and completed Impact Run, you can retrieve reports on the results.  
In order to make it possible to download extremely large amounts of data, the Impact Results Reports use the [[Downloads]] process.

## Impact Reports

There are currently 4 different Impact Result Reports available

> [!NOTE]
> All these reports work for US, Canadian, and International regions.

### Summary Economic Indicators
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results
- `{{baseUrl}}/impact-api/v2/impact-results/summary-economic-indicators`

### Detailed Economic Indicators
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results
- `{{baseUrl}}/impact-api/v2/impact-results/detailed-economic-indicators`

### Summary Taxes
- https://support.implan.com/hc/en-us/articles/18626179073179-Tax-Results
- `{{baseUrl}}/impact-api/v2/impact-results/summary-taxes`

### Detailed Taxes
- https://support.implan.com/hc/en-us/articles/18626179073179-Tax-Results
- `{{baseUrl}}/impact-api/v2/impact-results/detailed-taxes`

---

## 🥅 Report Filtering

There are common parameters that are shared among most Impact Result Reports.  
These parameters help control which data is included in the results.

| Parameter   | Location | Type      | Details                                                                 |
| ----------- | -------- | --------- | ----------------------------------------------------------------------- |
| runId       | body     | int       | The Impact Run Identifier.                                              |
| year        | body     | int?      | An optional Dollar Year for the Results - defaults to the current year. |
| groups      | body     | string[]? | Optional filters for included Group(s).                                 |
| models      | body     | string[]? | Optional filters for included Model(s)/Region(s).                       |
| events      | body     | string[]? | Optional filters for included Event(s).                                 |
| eventTags   | body     | string[]? | Optional filters for included Event Tags.                               |
| impactTypes | body     | string[]? | Optional filters for included Impact Types.                             |
| fileType    | body     | string?   | Optional specifier for how the Results will be formatted.               |

- `runId` - Can be found with [Impact Api v1 - Impacts](https://github.com/Implan-Group/api/wiki/Impacts) or as the first of two numbers in the URL in Implan Cloud's Results page.
	- ![[Pasted image 20260512081121.png]] - The **RunId** is `606865`.
- `year` - Must be between `1997` and `2060`, defaults to the current year.
- `fileType` - Must be **one** of `csv`, `json`, or `parquet` - defaults to `csv`.
	- This controls the format of the output file, but the data contained within will always be consistent.

For `groups`, `models`, `events`, `eventTags`, and `impactTypes`:
- Pass `null` in order to do no filtering.
- If you pass in an empty array `[]`, no results will be returned.
- You may specify one or more items in the array, all specified items will be what is returned.
- For `groups` and `models`, you do not have to (but can) include the year in parenthesis after the name.
	- _e.g. _ `Oregon Group` or `Oregon Group (2026)` will both work.
- The valid `impactTypes` are `Direct`, `Indirect`, and `Induced`.

---

### Examples:

```json
{
  "runId": 22096,
  "dollarYear": 2026,
  "groups": null,
  "models": null,
  "events": null,
  "eventTags": null,
  "impactTypes": null,
  "fileType": "csv",
}
```

```json
{
  "runId": 22096,
  "dollarYear": 2026,
  "groups": ["Old Oregon G"],
  "models": ["Oregon", "Wisconsin (2024)"],
  "events": null,
  "eventTags": ["Food"],
  "impactTypes": ["Direct", "Indirect", "Induced"],
  "fileType": "csv",
}
```