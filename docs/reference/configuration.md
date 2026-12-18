# Configuration

## Client settings

The service is hosted as part of the Arkivum platform. Users do not need to configure individual identification or scanning engines.

The tutorial uses these shell variables (not service deployment settings):

| Name | Purpose |
| --- | --- |
| `API_BASE_URL` | Assigned Wrapper API base URL |
| `ACCESS_TOKEN` | Authorised bearer token |
| `INGEST_PATH` | Path relative to the configured ingest location |
| `OPERATION_ID` | Identifier returned by request submission |

For access, see the [shared Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

## Per-request settings

| Setting | Normal default | Purpose |
| --- | --- | --- |
| `unpack` | false | Request unpacking of supported archive content |
| `extractContent` | false | Request extraction of supported content/technical metadata |
| `isArchive` | false | Indicate that the submitted source is a single archive |
| `output.format` | JSON | Select JSON report |

## Deployment

Engine versions, ingest limits, storage, credentials, scheduling and service configuration are managed by the Arkivum deployment operator. The documentation repository is not a standalone Docker Compose distribution of the Arkivum platform. User-facing engine/version information is available in the returned provenance where recorded.

The FFIS sidecar used in the tested integration has a per-file upload limit of 104,857,600 bytes (100 MiB). This is an identification-sidecar limit, not necessarily the Wrapper staging or dataset limit. Native Arkivum Tika runs separately from the FFIS sidecar. Availability and limits may vary by deployment; refer to the operator for applicable limits.
