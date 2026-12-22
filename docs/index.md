# Arkivum File Format Identification Service (FFIS)

The Arkivum FFIS identifies file formats and is accessible through the Arkivum EOSC EDEN Wrapper. The Arkivum FFIS returns candidate file format identifiers together with provenance information on which tools were used and how each tool decided which candidate file format identifiers to suggest.  

## What the service provides

- PRONOM, MIME/media type, Library of Congress FDD and Wikidata candidates from Siegfried's extended signatures.
- Additional results from Google Magika, Libmagic and Apache Tika identification.
- Evidence of how identifiers were obtained, including signature source, match basis, tool version and warnings where available.
- Per-file JSON reports.
- Identification of comma, tab, pipe and semicolon-delimited tabular data through Arkivum extensions to Apache Tika file format detection.

## Getting access

Please refer to the [Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper) for requesting access to the Arkivum FFIS (EDEN project partners only). 

## Start here

- [First identification with curl](tutorials/first-request-curl.md)
- [First identification in the web UI](tutorials/first-request-web-ui.md)
- [Interpret results and provenance](reference/result-container.md)
- [Scope and limitations](explanation/limitations.md)
