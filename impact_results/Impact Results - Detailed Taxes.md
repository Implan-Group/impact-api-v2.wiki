# Detailed Taxes
- https://support.implan.com/hc/en-us/articles/18626179073179-Tax-Results

> [!CAUTION]
> The results of this endpoint are in a different format than the `Detailed Taxes` from `Api V1` and are identical to the new `v2` reports in IMPLAN Cloud.

> [!NOTE]
> This endpoint works for US, Canadian, and International reports and the results are the same regardless of region.

---

### `GET {{baseUrl}}/impact-api/v2/impact-results/detailed-taxes`

- See [[ImpactResults#🥅 Report Filtering]] for the `json` body that must be included with requests.
- The response is a [[Glossary#DownloadCode]] that must be used with the [[DownloadStatus]] endpoint.

---

## 🧾Examples

#### 📤 Request

> `GET /impact-api/v2/impact-results/detailed-taxes`
> ```json
>{
>    "runId": 22096,
>    "dollarYear": 2026,
>    "groups": null,
>    "models": null,
>    "events": null,
>    "eventTags": null,
>    "impactTypes": null,
>    "fileType": "csv",
>}
> ```

#### 📥 Response

> `2TZAQMBE`

```csv
group_name,model_name,model_data_year,event_name,event_tags,impact_type,tax_split_description,transfer_code,transfer_description,paying_type_code,paying_type_description,value
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15030,Personal Tax: Motor Vehicle License,10007,Households 100-150k,0.38350240698231475
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15022,TOPI: Motor Vehicle License,8001,Tax on Production and Imports,1.8786108021493684
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15021,TOPI: Property Tax,8001,Tax on Production and Imports,363.74234793969453
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15025,TOPI: Special Assessments,8001,Tax on Production and Imports,3.3874139181665623
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15030,Personal Tax: Motor Vehicle License,10006,Households 70-100k,0.19152330190014333
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15030,Personal Tax: Motor Vehicle License,10002,Households 15-30k,0.015619836527331515
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,County,15030,Personal Tax: Motor Vehicle License,10005,Households 50-70k,0.14051977262775994
...
```