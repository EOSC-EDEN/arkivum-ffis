# Scope and limitations

| Area | Current behaviour |
| --- | --- |
| Candidate identifiers | Multiple tools and signatures; candidates are not guaranteed correct |
| Provenance | Retained per match when the tool provides it; native Tika's version/date may be absent |
| Precedence | No final Wrapper ranking or preferred identifier; ordering is not a confidence ranking |
| Conflicts | Visible through individual candidates and retained warnings; no comprehensive conflict classifier |
| Identification failures | No guarantee that all unknown matches or engine errors are retained in the public report |
| Size | Tested FFIS sidecar limit is 100 MiB per file; ask the operator for deployment-specific limits |
| Validation | Identification is not exhaustive format validation or a dataset quality verdict |
| Local deployment | Hosted Arkivum service; not a standalone local tool distribution |

An extension-only match is weaker evidence than a reliable content signature. Signature libraries sometimes identify overly broad or incorrect candidates, and tools can legitimately differ in specificity. Media types are reported as supplied; there is no independent guarantee that every value is registered with IANA.

Siegfried Deluxe can also contain Freedesktop.org signatures. The tested Wrapper excludes FREEDESKTOP.ORG as a standalone candidate scheme; MIME evidence from that signature source may still be present.

Users should examine the evidence rather than choosing the first candidate automatically. Future work includes precedence policy and improved explicit conflict, failure and low-confidence reporting.
