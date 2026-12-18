# Specification and implementation scope

The EDEN [CPP-008: File Format Identification](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-008.html) describes the preservation process supported by this service. The [CSC FFIS reference implementation](https://github.com/EOSC-EDEN/eden-ffis) provides an implementation and [specification examples](https://github.com/EOSC-EDEN/eden-ffis/blob/main/docs/specification.md).

Arkivum's implementation exposes FFIS through the shared Wrapper and retains file identification metadata in its ingest pipeline, also available in DQA. The Wrapper JSON uses candidate identifiers and provenance grouped by tool, drawing on the CSC structure while preserving the Wrapper's asynchronous operation and multi-file report container.

This is an implementation description, not a declaration of full EDEN conformance. See [Scope and limitations](explanation/limitations.md) for areas still to be addressed, particularly precedence and explicit reporting of conflicts and failures.
