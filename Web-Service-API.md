This page contains information about this program's web service API.

# Overview
This API allows the user to lookup, add, edit, and delete birth or death records. It is located in the `/api` path.

# Common Components
* The API mainly accepts and sends requests in the form of JSON format.
* Most common response codes when using this API are:

| Code  | Description |
| ------------- | ------------- |
| 200 | Request successful.  |
| 400 | The request is formatted wrong.  |
| 404 | Can not find the resource requested. |
| 405 | The URL does not support the request method provided. | 
| 422 | Semantics error, although the request is fine. |

