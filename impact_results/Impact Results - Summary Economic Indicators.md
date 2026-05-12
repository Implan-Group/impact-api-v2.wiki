# Summary Economic Indicators
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

### `GET {{baseUrl}}/impact-api/v2/impact-results/summary-economic-indicators`

- See [[ImpactResults#🥅 Report Filtering]] for the `json` body that must be included with requests.
- The response is a [[Glossary#DownloadCode]] that must be used with the [[DownloadStatus]] endpoint.

---

## 🧾Examples

#### 📤 Request

> `GET /impact-api/v2/impact-results/summary-economic-indicators`
> ```json
> {
> "runId": 22096,
>  "dollarYear": 2026,
>  "groups": ["Old Oregon G"],
>  "models": ["Oregon", "Wisconsin"],
>  "events": null,
>  "eventTags": ["Food"],
>  "impactTypes": ["Direct", "Indirect", "Induced"],
>  "fileType": "csv",
> }
> ```

#### 📥 Response

> `M2N56TGY`