This page contains information about this program's web service API.

# Overview
This API allows the user to lookup, add, edit, and delete birth or death records. It is located in the `/api` path.

# Common Components
* The API only accepts and sends requests in the form of JSON format. Sending anything other than a JSON formatted request would result in a `400` error.
* Most common response codes when using this API are:

| Code  | Description |
| ------------- | ------------- |
| 200 | Request successful.  |
| 400 | The request is formatted wrong.  |
| 404 | Can not find the resource requested. |
| 405 | The URL does not support the request method provided. | 
| 422 | Semantics error, although the request is fine. |

# Endpoints
This part covers all of the available endpoints.
## [GET] /api/records
Returns all records, birth and death.
Response example:
```
{
    "result": [
        {
            "id": 1,
            "period": 2005,
            "region": "Northland region",
            "births": 2067,
            "deaths": 1167
        },
        {
            "id": 2,
            "period": 2005,
            "region": "Auckland region",
            "births": 20745,
            "deaths": 6873
        },
		.
		.   And so on...
		.
    ]
}
```
## [POST] /api/records/create
Add a new birth or death record.
Example request:
```
{
    "period": 2022,
    "region": "Auckland region",
    "count": 123,
    "type": "birth"
}
```
Example response:
```
{
    "status": "Birth record created!",
    "metadata": [
        {
            "period": 2022,
            "region": "Auckland region",
            "count": 123
        }
    ]
}
```
## [PATCH] /api/records/update
Update a birth/death record.
Example request:
```
{
    "period": 2005,
    "region": "Northland region",
    "count": 1985,
    "type": "death"
}
```
Example response:
```
{
    "status": "Death record updated!",
    "metadata": [
        {
            "period": 2005,
            "region": "Northland region",
            "count": 1985
        }
    ]
}
```
## [DELETE] /api/records/delete
Delete a birth/death record.
Example request:
```
{
    "period": 2005,
    "region": "Northland region",
    "type": "birth"
}
```
Example response:
```
{
    "status": "Birth record deleted!",
    "metadata": [
        {
            "period": 2005,
            "region": "Northland region",
            "count": 1985
        }
    ]
}
```