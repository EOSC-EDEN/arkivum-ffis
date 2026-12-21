# Architecture

The Arkivum File Format Identification Service (FFIS) is accessed through the Arkivum EDEN Wrapper. 

```mermaid
flowchart TD
    U[Client or web UI] --> W[Arkivum EDEN Wrapper]
    W --> I[Arkivum ingest pipeline]
    I --> A[Arkivum extended Tika file format identification]
    I -->  F[EDEN File Format Identification Service]
    F --> S[Siegfried Deluxe signatures]
    F --> M[Google Magika]
    F --> L[Libmagic]
    F --> T[Tika]
    A --> W
    L --> W
    S --> W
    M --> W
    T --> W
    W --> R[JSON identifiers and provenance]
    R --> W
    W --> U
```

The Arkivum system executes both an extended version of Apache Tika and the EDEN FFIS reference implementation.  The results are combined and returned to the user.
