# Arkivum File Format Identification Service (FFIS)

The Arkivum FFIS identifies file formats through the EOSC EDEN Wrapper. It returns candidate identifiers together with available tool and match provenance. It is useful for understanding formats in a collection, investigating unexpected file extensions and informing subsequent preservation decisions.

## What the service provides

- PRONOM, MIME/media type, Library of Congress FDD and Wikidata candidates from Siegfried's extended signatures.
- Additional results from Google Magika, Libmagic and Arkivum's native Apache Tika identification.
- Evidence of how identifiers were obtained, including signature source, match basis, tool version and warnings where available.
- Per-file JSON reports for staged files and supported datasets.

The service can be requested independently of [Data Quality Assessment](https://eosc-eden.github.io/arkivum-dqa/), which also reports identification alongside other checks. The current FFIS output does not establish a definitive ranking or guarantee format validity.

## Getting access

Use the [Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper) for the shared registration, authentication, staging and access instructions. Obtain your assigned service URL and credentials from the service operator. This documentation repository does not provide its own accounts or host the processing service.

## Start here

- [First identification with curl](tutorials/first-request-curl.md)
- [First identification in the web UI](tutorials/first-request-web-ui.md)
- [Interpret results and provenance](reference/result-container.md)
- [Scope and limitations](explanation/limitations.md)
