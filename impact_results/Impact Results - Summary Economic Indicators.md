# Summary Economic Indicators
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

> [!CAUTION]
> The results of this endpoint are in a different format than the `Summary Economic Indicators` from `Api V1` and are identical to the new `v2` reports in IMPLAN Cloud.

> [!NOTE]
> This endpoint works for US, Canadian, and International reports and the results are the same regardless of region.

---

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

```csv
group_name,model_name,model_data_year,event_name,event_tags,impact_type,employment,labor_income,value_added,output
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,Direct,0.365566362813602,23658.321498924859,40236.994445639059,118382.75701683911
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,Indirect,0.27533124269392811,18569.386278414881,29084.290916857404,56176.397343775941
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,Induced,0.11124321243966567,7363.2839198617175,14145.327805058714,21872.905923227314
Old Oregon G,Oregon,2020,E4 - CO - Nuts,Food,Direct,2.2312037285619595,98723.06339829076,171243.73929042518,242469.40307218462
Old Oregon G,Oregon,2020,E4 - CO - Nuts,Food,Indirect,0.31435274011481895,21349.267785977023,28819.922352425136,48611.367070427841
Old Oregon G,Oregon,2020,E4 - CO - Nuts,Food,Induced,0.29576405994779736,19575.490435884971,37606.077305384068,58150.046888310346
```
