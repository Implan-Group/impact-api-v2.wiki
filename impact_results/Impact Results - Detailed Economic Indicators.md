# Detailed Economic Indicators
- https://support.implan.com/hc/en-us/articles/18432906602395-Summary-Detailed-Economic-Indicator-Results

> [!CAUTION]
> The results of this endpoint are in a different format than the `Detailed Economic Indicators` from `Api V1` and are identical to the new `v2` reports in IMPLAN Cloud.

> [!NOTE]
> This endpoint works for US, Canadian, and International reports -- **however**, the output format of the reports will differ:  
> `US+INTL`: Contains the data columns `output`, `employment`, `wage_and_salary_employment`, `proprietor_employment`, `employee_compensation`, `proprietor_income`, `taxes_on_production_and_imports`, and `other_property_income`.  
> `CAN`: Contains the data columns `output`, `employment`, `wage_and_salary_employment`, `gross_mixed_income`, `employee_compensation`, `proprietor_income`, `other_taxes_on_production_net_of_subsidies`, and `gross_operating_surplus`.  

---

### `GET {{baseUrl}}/impact-api/v2/impact-results/detailed-economic-indicators`

- See [[ImpactResults#🥅 Report Filtering]] for the `json` body that must be included with requests.
- The response is a [[Glossary#DownloadCode]] that must be used with the [[DownloadStatus]] endpoint.

---

## 🧾Examples

#### 📤 Request

> `GET /impact-api/v2/impact-results/detailed-economic-indicators`
> ```json
>{
>    "runId": 22096,
>    "dollarYear": 2026,
>    "groups": null,
>    "models": ["Oregon","Wisconsin"],
>    "events": null,
>    "eventTags": null,
>    "impactTypes": ["Direct","Indirect","Induced"],
>    "fileType": "csv",
>}
> ```

#### 📥 Response

> `M2N56TJY`

```csv
group_name,model_name,model_data_year,event_name,event_tags,industry_code,industry_description,impact_type,output,employment,wage_and_salary_employment,proprietor_employment,employee_compensation,proprietor_income,taxes_on_production_and_imports,other_property_income
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,1,Oilseed farming,Indirect,0.019024539133618602,3.5336031786549408e-08,1.0460844580116206e-08,2.4875187206433205e-08,0.0013405277416278646,0.0018780621813675789,-0.0013597239219721566,0.0078546682392521393
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,1,Oilseed farming,Induced,0.010000975624837821,1.8575734744148668e-08,5.4991424983370833e-09,1.3076592245811586e-08,0.00070469960792627815,0.00098727511693547901,-0.00071479081330922496,0.0041291063636402971
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,2,Grain farming,Indirect,5.0019746199342716,1.1529069721148877e-05,3.2532000732943581e-06,8.2758696478545185e-06,0.55454850781778786,0.28831532882806887,-2.0577964372117488,0.98307814000703597
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,2,Grain farming,Induced,14.440051442369933,3.3282927744692753e-05,9.3915663273216408e-06,2.3891361417371114e-05,1.6009095584502517,0.83232892932108171,-5.9405912002915526,2.8380189809434677
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,3,Vegetable and melon farming,Indirect,4.5689256019383677,2.5529784769409354e-05,1.8770160233753429e-05,6.7596245356559281e-06,0.68200319502343054,0.25345927949976799,-0.23972885581668313,1.0542649839856708
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,3,Vegetable and melon farming,Induced,34.011435436787878,0.00019004569171174034,0.00013972652403392751,5.0319167677812875e-05,5.0768845142458856,1.886770473326131,-1.784560137833064,7.8480300534730718
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,4,Fruit farming,Indirect,6655.741600459688,0.073559641390651673,0.051825862436079159,0.021733778954572514,1082.0524893728298,561.29540923735044,-351.7395337564825,1695.8161050092153
...
```