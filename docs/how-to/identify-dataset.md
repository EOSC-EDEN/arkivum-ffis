# Identify a dataset and test delimiters

## Identify staged content

Stage a directory or dataset in your assigned ingest location. Submit a request with the directory's relative path, following the [curl tutorial](../tutorials/first-request-curl.md). Use `isArchive: false` for a directory. For a supported single archive set `isArchive: true`; request `unpack: true` if you want the contained files identified rather than only the container. Confirm archive support and limits with the operator.

The report contains one result per discovered file. Use the reported file path to locate each result.

## Compare delimiter-separated data

Create non-sensitive sample files with consistent rows separated by commas, tabs, pipes and semicolons. Give some copies misleading extensions or no extension. Submit them together. In the JSON report, inspect native Tika observations:

```bash
jq '.results[] | {
  fileName,
  tika: [.provenance.tools[]? |
    select(.name == "tika" and
      .source == "arkivum-integrity:FileEntity.contentType") |
    .identifiers[]?]
}' ffis-result.json
```

Examples observed in Arkivum testing:

| Input | Native Tika MIME candidate |
| --- | --- |
| Comma-separated values | `text/csv` |
| Tab-separated values | `text/tab-separated-values` |
| Pipe-separated values | `text/csv; delimiter=pipe` |
| Semicolon-separated values | `text/csv; delimiter=semicolon` |

Other tools may report different candidates, for example plain text or an extension-based CSV/TSV match. Delimiter detection is not a guarantee that every row is valid or that a dataset has a consistent schema. Preserve MIME parameters when evaluating native Tika's result.
