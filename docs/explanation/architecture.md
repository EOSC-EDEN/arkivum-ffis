# Architecture

Arkivum provides FFIS through the shared EDEN Wrapper. Identification is part of the native ingest workflow rather than a direct public call to the CSC reference service.

```mermaid
flowchart TD
    A[Client or web UI] --> W[EDEN Wrapper]
    W --> I[Arkivum ingest pipeline]
    I --> T[Native Tika identification]
    I --> E[PRONOM enrichment microservice]
    C[CAS storage] --> E
    E --> F[FFIS sidecar]
    F --> S[Siegfried Deluxe signatures]
    F --> M[Google Magika]
    F --> L[Libmagic]
    T --> P[PCDM file entity content type]
    S --> E
    M --> E
    L --> E
    E --> N[PCDM Identifiers metadata]
    P --> W
    N --> W
    W --> R[JSON identifiers and provenance]
```

The enrichment service streams file content from CAS to the FFIS sidecar. This does not imply constant memory or unlimited size inside the sidecar or a full byte-by-byte validity check. The sidecar uses extended Siegfried signatures, including PRONOM, Tika MIME definitions, LoC and Wikidata. Native Arkivum Tika runs separately, using Arkivum's configured detection extensions.

The enrichment service retains identifier observations and available provenance in the PCDM Identifiers metadata namespace. The Wrapper also reads the file entity's stored content type to provide the native Tika observation. It projects these into a deduplicated candidate list and grouped evidence rather than exposing the internal PCDM representation.

DQA reuses file format information alongside its other checks; standalone FFIS requests only the metadata operation.
