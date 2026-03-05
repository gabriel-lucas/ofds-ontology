Question:

I want to generate an ontology from a data standard that is being created called OFDS (Open Fiber Data Standard). This is the latest draft. https://standard.ofds.info/en/0.4-dev/reference/


1. Data model reference. https://standard.ofds.info/en/0.4-dev/reference/data_model/
    Codelists. https://standard.ofds.info/en/0.4-dev/reference/codelists/
    Identifiers. https://standard.ofds.info/en/0.4-dev/reference/identifiers/
    Coordinate reference system. https://standard.ofds.info/en/0.4-dev/reference/crs/

2. Data format reference. https://standard.ofds.info/en/0.4-dev/reference/data_formats/
    JSON. https://standard.ofds.info/en/0.4-dev/reference/data_formats/json/
    JSON network. https://standard.ofds.info/en/0.4-dev/reference/data_formats/json/network_schema/
    JSON container. https://standard.ofds.info/en/0.4-dev/reference/data_formats/json/containers/
    CSV https://standard.ofds.info/en/0.4-dev/reference/data_formats/csv/
    GeoPackage https://standard.ofds.info/en/0.4-dev/reference/data_formats/geopackage/

    
I would like to generate the ontology but first I want to know what are the latest advancements in the ontology research and file formats? I know OWL2 but is was generated in 2012  and I want to know if there has been new formats or approaches to take into account.


Reply

Excellent, thank you for providing the context of the OFDS standard. It's a very timely question, as the field of ontology engineering is currently experiencing a significant shift. While OWL2 (from 2012) remains the foundational language for expressing ontologies, the surrounding ecosystem of how we create, validate, and use them has advanced considerably.

Here is a breakdown of the latest advancements in ontology research, file formats, and approaches, structured to help you plan the generation of an ontology for the OFDS.
🏛️ The Foundation: OWL2 is Still the Standard

First, it's important to know that OWL2 (Web Ontology Language) is not outdated. It is still the W3C recommendation and the core language for defining complex, formal ontologies . Its logical framework allows for powerful reasoning, which is essential for checking the consistency of your data model and inferring new relationships. Think of OWL2 as the stable, powerful engine; the advancements are in the bodywork, the control systems, and the ways we interact with it.
🚀 Key Advancements in the Ontology Ecosystem

Recent research and development have focused on making ontologies more accessible, maintainable, and integrated with modern data science workflows.

1. 🤖 The Rise of LLMs in Ontology Engineering
This is the most transformative trend. Large Language Models (LLMs) are shifting ontology engineering from a purely manual, expert-driven process to a semi-automated, human-in-the-loop one .

    Assisted Creation & Curation: LLMs can now suggest new classes, properties, and even candidate definitions from standard documentation like OFDS, dramatically accelerating the initial drafting process . Tools like "OntoChat" and "DeepOnto" are emerging to facilitate this .

    Ontology Mapping & Alignment: A major challenge is linking your new OFDS ontology to other established ones (e.g., for geospatial or organizational data). LLMs are being used to intelligently suggest and verify these complex mappings, improving interoperability .

    Populating Ontologies: LLMs can help extract instances from unstructured text to populate the ontology you build, although expert validation is still critical to ensure accuracy .

2. 📏 Validation and Shapes Languages
An ontology defines the schema (classes and properties). A newer, critical layer is defining the constraints on how that schema is used in practice. This is where SHACL (Shapes Constraint Language) comes in .

    For OFDS, you can use OWL to define that a Network has a geometry. You would use SHACL to specify business rules like "a Network MUST have exactly one geometry" or "the installedCapacity value MUST be a positive integer." This ensures data quality and compliance with the standard.

3. 🔗 Modern Serializations: JSON-LD is Key for Web Developers
While RDF/XML is still an option, the serialization landscape has evolved to meet developers where they are. JSON-LD (JSON for Linked Data) is now a W3C standard and is arguably the most practical format for a modern data standard like OFDS .

    It allows you to represent your ontology-based data in familiar JSON, making it immediately usable by web developers.

    It provides a clear, upgrade path to link your data to the wider world of Linked Data by including a @context.

📄 Comparing File Formats for Your OFDS Ontology

When you generate the ontology, you will likely want to provide it in multiple formats to serve different users. Here’s a comparison of the most relevant ones :
Format	Primary Use Case	Advantages for OFDS	Considerations
OWL (RDF/XML)	The canonical, formal ontology.	Standard for tools like Protégé; enables logical reasoning.	Can be verbose and harder for non-semantic web experts to read.
Turtle (Terse RDF Triple Language)	A human-readable RDF format.	More readable than RDF/XML; excellent for examples and documentation.	Less widely used in programming compared to JSON.
JSON-LD	Data exchange for web developers.	Perfect for developers; JSON is ubiquitous; easily integrates with web APIs.	The link to the ontology (the @context) needs to be managed carefully.
SKOS (Simple Knowledge Organization System)	Publishing codelists and taxonomies.	A W3C standard specifically for controlled vocabularies. Ideal for representing OFDS's Codelists in a machine-readable, linkable way .	Not designed for complex relationships between main entities like Network and Project.
SHACL	Defining data validation rules.	Essential for creating validation tools to check if OFDS data instances conform to the standard .	This is a separate, complementary artifact, not a replacement for the main OWL ontology.
💡 Recommendations for Your OFDS Project

Based on these advancements, here is a strategic approach for generating an ontology for the Open Fiber Data Standard:

    Leverage LLMs for the First Draft: Since you have the comprehensive documentation, you can use a Large Language Model to generate a first draft of the ontology. Provide the text from the Data model and Codelists sections to an LLM and ask it to output classes, properties, and individuals in a format like Turtle or even just a structured outline. This will save you immense time.

    Publish in Multiple Formats: Do not publish only an OWL file.

        Provide the OWL version as the formal, canonical reference.

        Provide a JSON-LD @context file. This is a crucial service for developers who want to publish OFDS data as JSON. It tells them how to map their JSON keys to your formal ontology.

        Publish the Codelists separately using SKOS. This makes them reusable and linkable.

    Develop SHACL Shapes: Create a SHACL file that encodes all the "MUST", "SHOULD", and "OPTIONAL" constraints from the standard. This turns the human-readable requirements into machine-actionable validation rules.

    Reuse Existing Ontologies: Check for existing, stable ontologies you can import. For example, for the Coordinate reference system, you should strongly consider using standard ontologies like GeoSPARQL . For basic concepts like Period of time or Organization, look at OWL-Time and the Organization Ontology .

What aspect of the OFDS standard are you most interested in modeling first? For example, are you starting with the core network components or the project and organizational structures? Knowing this could help me provide more specific guidance.