# Arkivum File Format Identification Service (FFIS)

The Arkivum File Format Identification Service (FFIS) is an implementation of the EOSC EDEN specification for file format identification. The Arkivum FFIA identifies file formats and can be accessed through the [Arkivum EOSC EDEN Wrapper](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper). 

The Arkivum FFIS combines multiple file format identification tools and signature libraries to provide file format identifiers alongside evidence of how those identifications were obtained.  

The Arkivum FFIS uses and builds upon the [EOSC EDEN FFIS](https://github.com/EOSC-EDEN/eden-ffis) 

The Arkivum FFIS supports digital preservation activities by helping users understand the file formats present within their collections and to inform subsequent preservation decisions.

## Documentation

Full this documentation can be found below:

- [Full service documentation](https://eosc-eden.github.io/arkivum-ffis/)

If you are an EOSC EDEN partner then you can register to use the Arkivum FFIS and the Arkivum EDEN Wrapper via the following:

- [Arkivum EDEN Wrapper and service registration](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper)

The Arkivum FFIS is not currently available for use outside of the EOSC EDEN consortium.

## Capabilities

The service provides:

- File format identification using multiple tools.
- Support for PRONOM, MIME, Library of Congress and Wikidata file format identifiers.
- Provenance, including tool versions, signature libraries, match evidence and available confidence scores.
- JSON reports for individual files.
- Identification of comma, tab, pipe and semicolon-delimited tabular data through Arkivum extensions to Apache Tika file format detection.

## Identification tools

| Tool | Purpose |
| --- | --- |
| Siegfried Deluxe | Signature-based identification using PRONOM, Tika MIME signatures, Library of Congress and Wikidata |
| Google Magika | Machine learning-based file format identification |
| Libmagic | Content-based file type identification |
| Extended Apache Tika | Arkivum extensions to Apache Tika that support enhanced IANA media type identification (MIME types), including enhanced delimiter detection for tabular data with comma, pipe and tab separated values |

The results include details of each identification tool to provide provenance for each file format identifier.
Different tools may produce different candidates, and the returned identifiers should not be interpreted as a definitive ranking or confirmation of format validity.


## EDEN specification

The Arkivum implementation builds upon the [EOSC EDEN FFIS reference implementation](https://github.com/EOSC-EDEN/eden-ffis) and aims to conform to the EDEN FFIS specification as far as practicable. 

## About this repository

This repository contains documentation for Arkivum's implementation of the EDEN File Format Identification Service.  The repository does not contain the source code of the Arkivum FFIS or Arkivum system.
