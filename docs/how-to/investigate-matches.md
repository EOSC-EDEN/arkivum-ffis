# Investigate conflicting identifications

The service returns candidates rather than a single guaranteed classification.

1. Identify a correctly named sample using the [curl tutorial](../tutorials/first-request-curl.md).
2. Stage a renamed copy (for example, a PDF with a `.txt` suffix) under a separate name and identify it again.
3. Compare the per-file identifiers and inspect the match basis and warnings. A byte signature is different evidence from a filename-only match.
4. Review agreement and disagreement between tools, including whether the candidate is a broad family or a specific version.
5. Verify unexpected results against the actual file content and relevant format documentation.

For a downloaded JSON report, inspect the retained matches and their sources:

```bash
jq '.results[] | {
  fileName,
  tools: [.provenance.tools[]? |
    {name, version, source, matches: [.matches[]? |
      {sourceIdentifier, sourceScheme, signatureLibrary, basis, warning, score}]}]
}' ffis-result.json
```

A Magika score, when available, is model-specific; it is not a score shared by all engines. A missing score must not be treated as zero. The absence of a warning does not prove a match is correct. Review the top-level candidates against these observations using the scheme and value.

See [Scope and limitations](../explanation/limitations.md) for current ranking and conflict-reporting boundaries.
