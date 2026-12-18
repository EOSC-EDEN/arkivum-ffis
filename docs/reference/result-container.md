# Result format and statuses

The standalone FFIS returns a JSON object with `operationId` and per-file `results`. Optional fields may be omitted.

| Field | Meaning |
| --- | --- |
| `fileName` | Reported name or path of the discovered file |
| `identifiers` | Distinct scheme/value candidate pairs; URIs where available |
| `provenance.tools` | Available observations grouped by tool |
| `provenance.tools[].identifiers` | Candidates supported by the tool |
| `provenance.tools[].matches` | Individual observations with identification evidence |

## Identifier schemes

| Scheme | Meaning |
| --- | --- |
| PRONOM | Format identifier, e.g. `fmt/18` |
| MIME | Reported media type; may include parameters or non-standard values |
| LOC | Library of Congress format description identifier, e.g. `fdd000533` |
| WIKIDATA | Wikidata entity identifier |

## Provenance

Each tool record contains a `name` and, where available, `version` and `source`. Match-level fields are:

| Field | Meaning |
| --- | --- |
| `identifiers` | Candidate pairs supported by this observation |
| `identificationDate` | Recorded time of identification |
| `signatureLibrary`, `signatureLibraryDetails` | Library name and reported details |
| `signatureFile`, `signatureCreated` | Signature filename and creation timestamp |
| `sourceIdentifier`, `sourceScheme` | Identifier/scheme of the underlying match |
| `basis` | Method or signature evidence for the match |
| `formatName`, `formatVersion` | Format description and version, when supplied |
| `warning` | Tool's warning text, when supplied |
| `score`, `modelName` | Magika score and model, when available |

The same scheme/value pair can occur in the file summary, tool summary and individual matches. Link them by scheme and value. This preserves multiple independent observations without ranking candidates. Siegfried's `tika` signature library is not a separate Tika run; the native Tika tool has its own provenance record.

## Example

The following abridged report is based on a real delimiter test with semicolon-delimited content and a misleading TSV extension. The operation identifier and path are shortened, and one signature-library observation is omitted. Notice how the extension-based TSV candidates and native Tika's semicolon candidate coexist.

```json
{
  "operationId": "00000000-0000-4000-8000-000000000001",
  "results": [
    {
      "fileName": "12-semicolon.tsv",
      "identifiers": [
        {
          "value": "x-fmt/13",
          "scheme": "PRONOM",
          "uri": "https://www.nationalarchives.gov.uk/pronom/x-fmt/13"
        },
        {
          "value": "text/tab-separated-values",
          "scheme": "MIME"
        },
        {
          "value": "fdd000533",
          "scheme": "LOC",
          "uri": "https://www.loc.gov/preservation/digital/formats/fdd/fdd000533.shtml"
        },
        {
          "value": "Q105859558",
          "scheme": "WIKIDATA",
          "uri": "https://www.wikidata.org/wiki/Q105859558"
        },
        {
          "value": "video/x-tsv",
          "scheme": "MIME"
        },
        {
          "value": "text/plain",
          "scheme": "MIME"
        },
        {
          "value": "text/csv; delimiter=semicolon",
          "scheme": "MIME"
        }
      ],
      "provenance": {
        "tools": [
          {
            "name": "siegfried",
            "version": "1.11.4",
            "identifiers": [
              {
                "value": "x-fmt/13",
                "scheme": "PRONOM",
                "uri": "https://www.nationalarchives.gov.uk/pronom/x-fmt/13"
              },
              {
                "value": "text/tab-separated-values",
                "scheme": "MIME"
              },
              {
                "value": "fdd000533",
                "scheme": "LOC",
                "uri": "https://www.loc.gov/preservation/digital/formats/fdd/fdd000533.shtml"
              },
              {
                "value": "Q105859558",
                "scheme": "WIKIDATA",
                "uri": "https://www.wikidata.org/wiki/Q105859558"
              },
              {
                "value": "video/x-tsv",
                "scheme": "MIME"
              }
            ],
            "matches": [
              {
                "identifiers": [
                  {
                    "value": "x-fmt/13",
                    "scheme": "PRONOM",
                    "uri": "https://www.nationalarchives.gov.uk/pronom/x-fmt/13"
                  },
                  {
                    "value": "text/tab-separated-values",
                    "scheme": "MIME"
                  }
                ],
                "identificationDate": "2026-12-17T12:24:45.362192Z",
                "signatureLibrary": "pronom",
                "signatureLibraryDetails": "DROID_SignatureFile_V125.xml; container-signature-20260119.xml",
                "signatureFile": "default.sig",
                "signatureCreated": "2026-09-27T12:04:15+10:00",
                "sourceIdentifier": "x-fmt/13",
                "sourceScheme": "PRONOM",
                "basis": "extension match tsv",
                "formatName": "Tab-separated Values",
                "warning": "match on extension only"
              },
              {
                "identifiers": [
                  {
                    "value": "text/tab-separated-values",
                    "scheme": "MIME"
                  }
                ],
                "identificationDate": "2026-12-17T12:24:45.362192Z",
                "signatureLibrary": "tika",
                "signatureLibraryDetails": "tika-mimetypes.xml (3.2.3, 2025-09-11)",
                "signatureFile": "default.sig",
                "signatureCreated": "2026-09-27T12:04:15+10:00",
                "sourceIdentifier": "text/tab-separated-values",
                "sourceScheme": "MIME",
                "basis": "extension match tsv",
                "warning": "match on filename only"
              },
              {
                "identifiers": [
                  {
                    "value": "text/tab-separated-values",
                    "scheme": "MIME"
                  },
                  {
                    "value": "fdd000533",
                    "scheme": "LOC",
                    "uri": "https://www.loc.gov/preservation/digital/formats/fdd/fdd000533.shtml"
                  }
                ],
                "identificationDate": "2026-12-17T12:24:45.362192Z",
                "signatureLibrary": "loc",
                "signatureLibraryDetails": "fddXML.zip (2025-12-09, DROID_SignatureFile_V125.xml, container-signature-20260119.xml)",
                "signatureFile": "default.sig",
                "signatureCreated": "2026-09-27T12:04:15+10:00",
                "sourceIdentifier": "fdd000533",
                "sourceScheme": "LOC",
                "basis": "extension match tsv",
                "formatName": "TSV, Tab-Separated Values",
                "warning": "match on extension only"
              },
              {
                "identifiers": [
                  {
                    "value": "Q105859558",
                    "scheme": "WIKIDATA",
                    "uri": "https://www.wikidata.org/wiki/Q105859558"
                  },
                  {
                    "value": "video/x-tsv",
                    "scheme": "MIME"
                  }
                ],
                "identificationDate": "2026-12-17T12:24:45.362192Z",
                "signatureLibrary": "wikidata",
                "signatureLibraryDetails": "wikidata-definitions-4.0.0 (2026-09-27)",
                "signatureFile": "default.sig",
                "signatureCreated": "2026-09-27T12:04:15+10:00",
                "sourceIdentifier": "Q105859558",
                "sourceScheme": "WIKIDATA",
                "basis": "extension match tsv",
                "formatName": "Time Shift Video"
              }
            ]
          },
          {
            "name": "libmagic",
            "version": "5.46",
            "identifiers": [
              {
                "value": "text/plain",
                "scheme": "MIME"
              }
            ],
            "matches": [
              {
                "identifiers": [
                  {
                    "value": "text/plain",
                    "scheme": "MIME"
                  }
                ],
                "identificationDate": "2026-12-17T12:24:45.362192Z",
                "signatureLibrary": "libmagic",
                "signatureLibraryDetails": "file-5.46\nmagic file from /etc/magic:/usr/share/misc/magic",
                "basis": "mime magic",
                "formatName": "ASCII text"
              }
            ]
          },
          {
            "name": "tika",
            "source": "arkivum-integrity:FileEntity.contentType",
            "identifiers": [
              {
                "value": "text/csv; delimiter=semicolon",
                "scheme": "MIME"
              }
            ],
            "matches": [
              {
                "identifiers": [
                  {
                    "value": "text/csv; delimiter=semicolon",
                    "scheme": "MIME"
                  }
                ],
                "sourceIdentifier": "text/csv; delimiter=semicolon",
                "sourceScheme": "MIME"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

The example is deliberately not a definitive classification. In particular the Wikidata Time Shift Video result is inconsistent with the tested textual data.

## Request statuses

| Status | Meaning |
| --- | --- |
| SUBMITTED | Request recorded |
| DISPATCHING_TO_ARKSYS | Dispatch in progress |
| WAITING_ON_ARKIVUM | Waiting for Arkivum processing |
| COLLECTING_RESULTS | Collecting operation outputs |
| CLEANING_UP | Cleanup in progress |
| COMPLETED | Processing completed |
| FAILED | Request failed |
| CANCELLATION_REQUESTED | Cancellation requested |
| CANCELLED | Request cancelled |

Use `resultAvailable` to determine whether the report can be retrieved. A completed operation does not imply every check succeeded, that every field is available, or that the data meets a preservation policy.

A completed request means the Wrapper has finished collecting results, not that every tool succeeded or every candidate is correct. Standalone FFIS does not return the DQA checksums, file size or virus-scan report. Use [DQA](https://eosc-eden.github.io/arkivum-dqa/) for those fields.
