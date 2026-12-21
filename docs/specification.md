# Specification and implementation scope

The Arkivum FFIS supports EDEN [CPP-008: File Format Identification](https://eosc-eden.github.io/wp1-cpp-descriptions/cpp-008.html). The Arkivum FFIS is built upon the [EOSC EDEN FFIS reference implementation](https://github.com/EOSC-EDEN/eden-ffis), which implements the [EDEN FFIS specification](https://github.com/EOSC-EDEN/eden-ffis/blob/main/docs/specification.md).

Arkivum's implementation embeds the FFIS within Arkivum's cloud hosted SaaS digital preservation service and exposes the FFIS through a wrapper around the Arkivum service.  This allows bulk file format identification for large numbers of files within big datasets. The wrapper returns JSON for each file that has been processed and this contains file format identifiers and provenance information that is grouped by file format identification tool.

See [Scope and limitations](explanation/limitations.md) for areas still to be addressed, particularly precedence and explicit reporting of conflicts and failures.
