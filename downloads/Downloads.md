# Impact Api v2 - Downloads

In order to return all the results of a report regardless of the amount of data contained within, the process of downloading information from IMPLAN has changed for Impact Api v2.

## Steps:
1. Choose one of the reports in [[ImpactResults]], ensure that you have filled out the body of the request correctly, and submit it.
	- If any of the parameters were incorrect, a `4XX` or `5XX` response will explain which ones were wrong.
2. The endpoint will return a `200 OK` along with a [[Glossary#DownloadCode]] that you will use to retrieve the status of the download.
3. Use the Download Code with the [[DownloadStatus]] endpoint to wait for it to complete.
4. Once the status returns a `Completed`, a `presignedUrl` will be provided to download the report.
	- Copy this link into any browser to download the file.
