# `Impact Api v2` - Downloads

To solve the problem of waiting for extremely large downloads to complete causing timeouts, a new asynchronous Downloads process has been created.  

All report downloads from `Impact Api v2` follow this exact process:

1. Look at the endpoint for the report you want to download (such as one from [[ImpactResults]]).
2. That endpoint will detail what parameters you need to submit with the request (as a JSON body).
3. Submit your request with all required parameters to that endpoint.
	- If any of the parameters were invalid, a `4XX` response will be returned that explained which ones and why.
4. If the parameters are all valid, a `200 OK` will be returned along with a string [Download Code](Glossary#DownloadCode).
5. Take that code to the [Download Status](DownloadStatus) endpoint and follow the instructions there on how to submit that Code.
6. Wait until the status returns `Completed` and use the `presignedUrl` to download the generated report.
	- You can enter the `url` into a web browser to download the file.
	- You can use [curl](https://curl.se/) with `curl -L -O "{presignedUrl}"`
	- Almost all languages that can send REST requests also have a way to download a file from an `url`.