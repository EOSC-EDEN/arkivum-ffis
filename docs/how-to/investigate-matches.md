# Example: File Format Identification Warnings or Conflicts

File format identification tools do not all use the same strategy for identifying the format of a file.  Some tools will use signatures such as PRONOM that match file content to an identifier.  Not all tools use the same signatures.  Other tools rely on the file extension.  Sometimes, if a file has the 'wrong' extension, e.g. `.txt` on a PDF file, then this can result in file format identification tools providing warnings about the file.

Start by using a file such as a PDF document that has the correct extension, e.g. a `PDF/A` file that has a filename such as `myfile.pdf`

Use the FFIS to generate file format identifiers for the file and inspect the results.

Rename the file to change the extension, e.g. replace `.pdf` with `.txt`.

Repeat file format identification and inspect the results.

Compare the two results.

You should see that the FFIS returns multiple candidate file format identifications rather than a single guaranteed classification.

1. Run FFIS on each file, e.g using the [curl tutorial](../tutorials/first-request-curl.md).
2. Compare the per-file identifiers and inspect the match basis and warnings. 
4. Review agreement and disagreement between tools, including whether the candidate is a broad family or a specific version.
5. Verify unexpected results against the actual file content and relevant format documentation.

If you download the JSON report, you can inspect the retained matches and their sources on the command line like this:

```bash
jq '.results[] | {
  fileName,
  tools: [.provenance.tools[]? |
    {name, version, source, matches: [.matches[]? |
      {sourceIdentifier, sourceScheme, signatureLibrary, basis, warning, score}]}]
}' ffis-result.json
```

Some examples are provided below for identifications from different tools for the same PDF file (in this case the file format is PDF/A 3a, which is a subset of the PDF 1.7 specification).  Notice how file format identification ranges from the generic, e.g. `application/pdf`, through to identifying the PDF version, e.g. `PDF version 1.7` and the very specific, e.g. `PDF/A 3a`.

```
"sourceIdentifier" : "fmt/479",
"sourceScheme" : "PRONOM",
"formatName" : "Acrobat PDF/A - Portable Document Format",
"formatVersion" : "3a",
```

```
"sourceIdentifier" : "application/pdf",
"sourceScheme" : "MIME",
"formatName" : "Portable Document Format",
```

```
"sourceIdentifier" : "fdd000030",
"sourceScheme" : "LOC",
"formatName" : "PDF (Portable Document Format) Family",
```

```
"sourceIdentifier" : "Q26549229",
"sourceScheme" : "WIKIDATA",
"formatName" : "Portable Document Format/Archive, version 3 Unicode",
```

```
"signatureLibrary" : "libmagic",
"basis" : "mime magic",
"formatName" : "PDF document, version 1.7, 12 page(s)"
```
