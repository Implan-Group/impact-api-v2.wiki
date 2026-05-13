To retrieve the status of a Download, you call this endpoint with a valid [[Glossary#DownloadCode]] and it will return information about the download's status.


## `/impact-api/v2/downloads/status?downloadCode={{downloadCode}}`

- A valid [[Glossary#DownloadCode]] must be passed in the Query Path.
- If the code is invalid or you do not have access to the download, an error status will be returned.
- The result contains status information about the download:

| Property     | Type     | Details                                                                                    |
| ------------ | -------- | ------------------------------------------------------------------------------------------ |
| downloadCode | string   | The same DownloadCode that was passed into the request.                                    |
| updateDate   | dateTime | The last time the status of this download was updated (in UTC).                            |
| progress     | string   | The current progress of the download. Will say `Completed` when it is ready for download.  |
| details      | string?  | Additional details about the download, if any.                                             |
| fileType     | string   | The type of file that will be downloaded (`csv`, `json`, or `parquet`).                    |
| rowsAffected | int?     | Once the download is ready, the number of rows of data that will be contained in the data. |
| presignedUrl | string?  | Once the download is completed, this will contain the URL of the report.                   |

  > [!NOTE]
  > Any given `presignedUrl` remains valid for 15 minutes after generation. If the report has expired, simply hit this endpoint again with the same DownloadCode and a new one will be generated for you -- no need to rerun the report!
  

### Examples:

This is what a request looks like when the download is still in progress:
```json
{
    "downloadCode": "P1A6ZJS4",
    "updateDate": "2026-05-13T17:23:13",
    "progress": "Processing",
    "details": null,
    "fileType": "Csv",
    "rowsAffected": null,
    "presignedUrl": null
}
```

And when it has completed:
```json
{
    "downloadCode": "P1A6ZJS4",
    "updateDate": "2026-05-13T17:23:14",
    "progress": "Completed",
    "details": null,
    "fileType": "Csv",
    "rowsAffected": 7,
    "presignedUrl": "https://s3-implan-int-largedownloads.s3.us-east-1.amazonaws.com/P1A6ZJS4_000........."
}
```