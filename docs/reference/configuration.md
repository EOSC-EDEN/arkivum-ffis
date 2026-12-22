# Configuration

## Client settings

The FFIS is hosted as part of the Arkivum SaaS digital preservation solution. Users do not need to configure individual identification or scanning engines.

The API tutorial uses these shell variables:

| Name | Purpose |
| --- | --- |
| `API_BASE_URL` | Assigned Wrapper API base URL |
| `ACCESS_TOKEN` | Authorised bearer token |
| `INGEST_PATH` | Path relative to the configured ingest location |
| `OPERATION_ID` | Identifier returned by request submission |

For requesting access to the FFIS, see the [Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

## Per-request settings

| Setting | Normal default | Purpose |
| --- | --- | --- |
| `unpack` | false | Request unpacking of supported archive content, e.g. if the dataset contains tar or zip files. |
| `extractContent` | false | Request extraction of metadata from files |
| `isArchive` | false | Indicate that the submitted source is a single archive file, e.g. a zip file.|
| `output.format` | JSON | Select JSON report |

## Deployment

The Arkivum FFIS is part of a cloud hosted service from Arkivum and no local deployment is needed or available.

Some of the file format identification tools used in the FFIS are limited to 100 MiB per file. This is an identification limit and does not prevent larger files being processed by the Arkivum EDEN Wrapper or other parts of the Arkivum system.  
