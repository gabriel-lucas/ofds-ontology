# OFDS Ontology Generation Project

Developing a comprehensive, machine-readable ontology for the **Open Fiber Data Standard (OFDS) Draft 0.4.0**.

## Overview

The goal of this project is to transform the [Open Fiber Data Standard (OFDS)](https://standard.ofds.info/en/0.4-dev/) from a documentation-based standard into a formal ontology. This will enable advanced data validation, logical reasoning, and seamless integration with the wider Linked Data ecosystem.

By leveraging modern ontology engineering practices, we aim to provide a robust framework for fiber network data interoperability.

## Key Features

- **Formal OWL2 Core**: A stable, logic-based foundation for consistency checking and reasoning.
- **Multiple Serializations**: Available in OWL/XML, Turtle (for readability), and JSON-LD (for web developers).
- **Integrated Codelists**: Representation of OFDS codelists using **SKOS** (Simple Knowledge Organization System).
- **Data Validation**: **SHACL** (Shapes Constraint Language) shapes for enforcing standard-compliant data quality.
- **LLM-Assisted Engineering**: Utilizing Large Language Models for efficient drafting and curation of terms.
- **Interoperability**: Strategic mappings to existing standards like **GeoSPARQL**, **OWL-Time**, and the **Organization Ontology**.

## Standard Reference

This project is built against the **OFDS 0.4-dev** draft:
- [Data Model Reference](https://standard.ofds.info/en/0.4-dev/reference/data_model/)
- [Codelists](https://standard.ofds.info/en/0.4-dev/reference/codelists/)
- [Identifiers](https://standard.ofds.info/en/0.4-dev/reference/identifiers/)
- [Coordinate Reference Systems](https://standard.ofds.info/en/0.4-dev/reference/crs/)

## Target Formats

- `ofds-core.owl`: Canonical OWL2 ontology.
- `ofds-core.ttl`: Human-readable Turtle format.
- `ofds-context.jsonld`: JSON-LD `@context` for developer convenience.
- `ofds-codelists.skos`: SKOS representation of controlled vocabularies.
- `ofds-validation.shacl`: SHACL shapes for data conformance.

## File format Validation
- [OWL Validator](https://www.itb.ec.europa.eu/shacl/semicstyleguide/upload) Select Group: Style Guide and Validate for OWL. Content Syntax RDF/XML.
- [TTL Validator](http://ttl.summerofcode.be/)


## Getting Started

*(Instructions for using the ontology in tools like Protégé or integrating it into applications will be added as implementation progresses.)*

## Reference

https://interoperable-europe.ec.europa.eu/collection/interoperability-test-bed-repository/solution/interoperability-test-bed/news/new-semic-style-guide-validator-available


https://www.daml.org/

## License

*(Specify License, e.g., Apache 2.0 or CC-BY 4.0)*
