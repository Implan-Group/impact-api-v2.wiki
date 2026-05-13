# Summary Taxes
- https://support.implan.com/hc/en-us/articles/18626179073179-Tax-Results

> [!CAUTION]
> The results of this endpoint are in a different format than the `Summary Taxes` from `Api V1` and are identical to the new `v2` reports in IMPLAN Cloud.

> [!NOTE]
> This endpoint works for US, Canadian, and International reports -- **however**, the output format of the reports will differ:  
> `US`: Contains the data columns `sub_county_general`, `sub_county_special_districts`, `county`, `state`, `federal`.  
> `CAN`: Contains the data columns `federal_general_government`, `provincial_and_territorial_general_governments`, `local_general_governments`, `indigenous_general_governments`, `canada_pension_plan`, and `quebec_pension_plan`.  
> `INTL`: Contains the data columns `total`.  

---

### `GET {{baseUrl}}/impact-api/v2/impact-results/summary-taxes`

- See [[ImpactResults#🥅 Report Filtering]] for the `json` body that must be included with requests.
- The response is a [[Glossary#DownloadCode]] that must be used with the [[DownloadStatus]] endpoint.

---

## 🧾Examples

#### 📤 Request

> `GET /impact-api/v2/impact-results/summary-taxes`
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

> `UZUD95G0`

```csv
group_name,model_name,model_data_year,event_name,event_tags,impact_type,sub_county_general,sub_county_special_districts,county,state,federal
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Direct,732.4743341860551,1154.0824673225234,450.93391021815131,2113.5865443319399,4673.4880347491471
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Indirect,399.84678123815877,629.99292297420857,252.57861282180784,1888.7731821708549,5476.5587315448292
New Oregon G,Oregon,2023,E1 - IO - 102 Wine,Food,Induced,254.27709519690671,400.63652969225507,159.75533060384029,970.84678499492554,2543.3718728765866
New Oregon G,Oregon,2023,E4 - CO - Nuts,Food,Direct,2205.4626858716779,3474.8848838935905,1388.0562749329911,12624.726772369964,37982.448854642178
New Oregon G,Oregon,2023,E4 - CO - Nuts,Food,Indirect,454.59680870212793,716.2556802027234,286.25630784865069,2252.3724831069931,6705.810659295058
New Oregon G,Oregon,2023,E4 - CO - Nuts,Food,Induced,1274.4088744581893,2007.9462835339,800.66403141842568,4866.0305337175887,12748.888314265143
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,Direct,523.34291719108558,837.3916943848933,346.90684391083687,1747.9852399557283,4572.3953428566037
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,Indirect,185.99075617397946,297.59804824619056,130.44634230824641,1084.6815223254903,3746.1791129582607
Old Oregon G,Oregon,2020,E1 - IO - 102 Wine,Food,Induced,243.30174221138682,389.30385302849686,158.23158286351017,609.13237891635072,1227.284799332097
Old Oregon G,Oregon,2020,E4 - CO - Nuts,Food,Direct,-5059.6543243642955,-8095.9474320911659,-2973.2493593057811,347.50511434284817,30895.962931575697
Old Oregon G,Oregon,2020,E4 - CO - Nuts,Food,Indirect,294.51589828324978,471.24775942328483,191.5665554335973,1260.2624853479847,4033.0470020850303
Old Oregon G,Oregon,2020,E4 - CO - Nuts,Food,Induced,646.85659586516329,1035.0265596414229,420.68251832583269,1619.4159838785631,3262.683136395327
Wisconsin G,Wisconsin,2024,E1 - IO - 102 Wine,Food,Direct,305.20825370047964,366.69803381989317,220.78391602757779,1290.7303536070388,3057.7443833924449
Wisconsin G,Wisconsin,2024,E1 - IO - 102 Wine,Food,Indirect,312.69307687768799,375.58671368299599,226.29045023245669,1470.6884145504218,4230.7950496402391
Wisconsin G,Wisconsin,2024,E1 - IO - 102 Wine,Food,Induced,207.73551209354841,249.59040227280508,150.27162629774705,849.21299799052053,1942.3329573273484
Wisconsin G,Wisconsin,2024,E4 - CO - Nuts,Food,Direct,1794.0601945758399,2155.5698593774055,1297.7529789156524,6985.6791925550933,15576.384127407508
Wisconsin G,Wisconsin,2024,E4 - CO - Nuts,Food,Indirect,323.12703786346515,388.09803572864189,233.85946291520679,1544.4818786275646,4628.6722226545471
Wisconsin G,Wisconsin,2024,E4 - CO - Nuts,Food,Induced,597.02469578389764,717.31413303625538,431.87553375110446,2440.7457527890228,5583.1386250704745
```