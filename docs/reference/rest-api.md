# REST API

The Arkivum FFIS uses the Arkivum EDEN Wrapper REST API. The base URL and credentials are provided to EDEN project partners when they request access to the [EDEN Wrapper](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper). 

All examples use HTTPS and bearer authentication.

## Endpoints

| Method | Relative path | Purpose |
| --- | --- | --- |
| POST | `/wrapper-requests/upload` | Upload (stage) a source file using multipart upload. This does not start file format analysis |
| POST | `/wrapper-requests` | Submit a FFIS request |
| GET | `/wrapper-requests/{operationId}` | Retrieve request status |
| GET | `/wrapper-requests/{operationId}/results` | Retrieve the selected results |
| GET | `/wrapper-requests/{operationId}/results/download` | Download the result as a file |
| GET | `/wrapper-requests?page=0&size=25` | List requests belonging to the authenticated user |

The upload endpoint requires the multipart field `file` and the `folder` parameter. It supports optional `overrideExisting` (default false) and `reason` parameters. Use the returned `ingestPath` as the request source. See the shared Wrapper documentation for the full upload and authentication process.

## Submit a request

```json
{
  "service": "file-format-identification",
  "source": {
    "ingestPath": "example.csv"
  },
  "options": {
    "unpack": false,
    "extractContent": false,
    "isArchive": false
  },
  "output": {
    "format": "JSON"
  }
}
```

| Property | Type | Required | Meaning |
| --- | --- | --- | --- |
| `service` | string | Yes | `file-format-identification` |
| `source.ingestPath` | string | Yes | Relative path to the uploaded files |
| `options.unpack` | boolean | No | Request unpacking of archive files in the upload, e.g. zip files |
| `options.extractContent` | boolean | No | Request metadata extraction from the files |
| `options.isArchive` | boolean | No | The upload is a single file that is in an archive format, e.g. a single zip file |
| `output.format` | string | No | `JSON` (default) |

The optional processing flags default to false in ordinary requests. Explicitly set them when the intended behaviour matters. See [Configuration](configuration.md). JSON is the documented output format. 

Success returns HTTP 202 with an `operationId`, `service` and `status`, as well as a Location header pointing to the request status resource.

## Poll and retrieve results

The status response contains `operationId`, `operations`, `status`, `createdAt`, `updatedAt`, `finishedAt`, `resultAvailable`, `errorCode` and `errorMessage`. 

Poll with a delay; retrieve results once `resultAvailable` is true. Results return HTTP 200 and use `application/json`. See [Result format and statuses](result-container.md).


## HTTP status codes

| Code | Meaning |
| --- | --- |
| 200 | Status, upload or report retrieved successfully |
| 202 | Request accepted for asynchronous processing |
| 400 | Invalid input or request |
| 401 | Missing or invalid authentication |
| 403 | Caller is not permitted to perform the action |
| 404 | Source or operation not found, or operation not accessible to the caller |
| 409 | Results not yet available or upload conflict |
| 500 | Unexpected Wrapper error |
| 502 | Downstream service communication failure |
