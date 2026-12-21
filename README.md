# Arkivum File Format Identification Service (FFIS)

The Arkivum File Format Identification Service (FFIS) identifies
file formats through the Arkivum EOSC EDEN Wrapper. It combines
multiple identification tools and signature libraries to provide
file format identifiers alongside evidence of how those
identifications were obtained.

The service supports digital preservation activities by helping
users understand the formats present within their collections,
investigate unexpected file extensions and inform subsequent
preservation decisions.

## Documentation

A more comprehensive variant of this documentation can be found below:

- [Full service documentation](https://eosc-eden.github.io/arkivum-ffis/)

You may register for the Arkivum EDEN Wrapper via the following:
- [Arkivum EDEN Wrapper and service registration](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper)

More on this below.

## Capabilities

The service provides:

- File format identification using multiple tools.
- PRONOM, MIME, Library of Congress and Wikidata identifiers.
- Identification provenance, including tool versions, signature
  libraries, match evidence and available confidence scores.
- JSON reports for individual files and supported datasets.
- Identification of comma, tab, pipe and semicolon-delimited
  tabular data through native Arkivum Tika detection.

## Identification tools

| Tool | Purpose |
| --- | --- |
| Siegfried Deluxe | Signature-based identification using PRONOM, Tika MIME signatures, Library of Congress and Wikidata |
| Google Magika | Machine learning-based file format identification |
| Libmagic | Content-based file type identification |
| Apache Tika | Native Arkivum media type identification, including enhanced delimiter detection |

The results retain evidence from each identification tool.
Different tools may produce different candidates, and the
returned identifiers should not be interpreted as a definitive
ranking or confirmation of format validity.

## Accessing the service

FFIS is available through the Arkivum EDEN Wrapper, which
provides a common interface for accessing Arkivum's digital
preservation and file analysis services.

For registration, authentication and service access, consult
the [Arkivum EDEN Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

File format identification is also available as part of the
[Arkivum Data Quality Assessment service](https://eosc-eden.github.io/arkivum-dqa/).

Which provides a much more comprehensive file-format analysis.

## EDEN specification

The Arkivum implementation draws on the
[EOSC EDEN FFIS reference implementation](https://github.com/EOSC-EDEN/eden-ffis)
and aims to conform to the EDEN FFIS specification as far as
practicable. Much is yet to change for this implementation currently, however.

## About this repository

This repository contains documentation for Arkivum's
implementation of the EDEN File Format Identification Service,
rather than a standalone distribution of the Arkivum platform.