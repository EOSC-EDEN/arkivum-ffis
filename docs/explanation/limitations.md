# Scope and limitations

| Area | Current behaviour |
| --- | --- |
| Candidate identifiers | Multiple tools and signatures are used for file format identification. Identifiers should be considered best efforts by these tools and are not guaranteed to be correct |
| Provenance | Where available, information is returned to the user such as why a tool has given a match and the version of the signature library used. However, for Arkivum's extended version of Tika, the version/date may be absent |
| Precedence | When multiple identifications are made, no ranking or preferred identifier is provided to the user. The ordering of results as given to the user is not a ranking |
| Conflicts | Conflicting identifications by one or more tools are visible to the user through provenance information such as warnings. However, the FFIS does not include a conflict resolver |
| Identification failures | There is no guarantee that all failed matches or engine errors are available in the report to the user|
| Size | The EDEN FFIS that has been embedded into the Arkivum system has a limit is 100 MiB per file |
| Validation | File format identification is not the same thing as file format validation or conformance.  The FFIS does not check conformance to file format specifications |
| Local deployment | The Arkivum FFIS is a cloud hosted SaaS that is depolyed and managed by Arkivum service. A standalone local installation is not available |

Note that file format identification is not perfect science.  Not all file formats can be identified or will be identified correctly:

- Sometimes file format identification will fall-back to an extension-only match. This is weaker evidence than a reliable content signature based on the contents of a file.  

- File format signatures sometimes identify overly broad or incorrect file formats, e.g. generic text formats.

- Different tools use different approaches and can differ in their results and specificity.

- Reporting of IANA Media types is supported and includes reference to IANA's media type registry. However, there is no guarantee that a given media type is registered with IANA.

- Users should examine the evidence rather than choosing the first candidate automatically. Future work includes extending the FFIS to include a precedence policy and improved conflict resolution, failure management and warnings of low-confidence.
