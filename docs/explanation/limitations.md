# Scope and limitations

| Area | Current behaviour |
| --- | --- |
| Candidate identifiers | Multiple tools and signatures are used for file format identification; identifiers are best efforts by these tools and are not guaranteed to be correct |
| Provenance | Retained per match when the tool provides it; for Arkivum's extended version of Tika, the version/date may be absent |
| Precedence | No ranking or preferred identifier is provided; the ordering of results as given to the user is not a confidence ranking |
| Conflicts | Visible through individual candidates and warnings; the FFIS does not include a conflict resolver |
| Identification failures | No guarantee that all unknown matches or engine errors are available in the report |
| Size | Tested FFIS sidecar limit is 100 MiB per file; ask Arkivum for deployment-specific limits |
| Validation | File format identification is not the same thing as file format validation or conformance |
| Local deployment | The Arkivum FFIS is a cloud hosted SaaS that is depolyed and managed by Arkivum service; a standalone local installation is not available |

Note that file format identification is not perfect for all file formats:

- Sometimes file format identification will fall-back to an extension-only match. This is weaker evidence than a reliable content signature based on the contents of a file.  

- File format signatures sometimes identify overly broad or incorrect file formats

- Different tools use different approaches and can differ in specificity.

- Reporting of IANA Media types is supported and includes reference to IANA's media type registry. However, there is no guarantee that media type is registered with IANA.

- Siegfried Deluxe ca Freedesktop.org signatures. The tested Wrapper excludes FREEDESKTOP.ORG as a standalone candidate scheme, however MIME type reporting from may still be present.

- Users should examine the evidence rather than choosing the first candidate automatically. Future work includes extending the FFIS to include a precedence policy and improved conflict resolution, failure management and warnings of low-confidence.
