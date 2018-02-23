# Enabling B2SHARE to behave as a FAIR Data Point: proof-of-concept

## Project scope
This Figure illustrates the simplified lifecycle of EUDAT [1] data management approach supported by the FAIR data principles. The highlighted parts limit the scope of this project for B2SHARE service [2], fitting into: 
* Preserving data with metadata for interoperability and reuse; and 
* Re-using data with metadata for findability.

![Scope](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/scope.png) 

## Project goal
**Design problem:** how to improve the “FAIRness” of B2SHARE?

How to make B2SHARE compliant with the FAIR data principles?

The goal of B2SHARE-FAIR project is to demonstrate how B2SHARE can behave as a FDP. This POC demonstrates how to enable EUDAT B2SHARE to be compliant with the FAIR Data Point (FDP) specification [3], i.e. enable B2SHARE to capture metadata as FDP by implementing a proxy of B2SHARE API interfaces. 
FDP metadata specification consists of 4 layers of metadata: 
* **L1. Metadata about the data repository**
* **L2. Metadata about the catalog/groups of datasets**
* **L3. Metadata about the datasets**
* **L4. Metadata about the dataset’s distributions**
 
The content of these metadata needs to be stored and, once having the metadata stored, the metadata needs to be exposed also according to FDP specification.

## Requirements

**R1. Develop “non-intrusive” solution (decoupled to B2SHARE):** use B2SHARE REST API to access data.

**R2. Improve semantic interoperability of B2SHARE:** enable B2SHARE REST API to provide semantic data (annotated).

**R3. Identify mappings between B2SHARE and FDP:** align B2SHARE terminology with FDP metadata layers.

An ontological analysis of B2SHARE service was performed and the main parts of the conceptual model are illustrated below:
* B2SHARE information system:
![B2SHARE information system](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/conceptualmodel_B2SHARE_system.png) 

* B2SHARE entities:
![B2SHARE entities ("concepts")](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/conceptualmodel_B2SHARE_entities.png) 

**Obs.:** The ontological language OntoUML [4], the language of the Unified Foundational Ontology (UFO), was used.

Basic concepts (from [5]):
1. **(Scientific) community**: roles of creating and maintaining metadata schemas and curating the datasets which are part of a scientific domain or research project. B2SHARE users can be part of one or more communities. 
2. **Community administrator**: selected member of a community with grants needed for the metadata schema definitions and record curation tasks.
3. **Record**: Any user can upload scientific datasets into B2SHARE within a data record. A record is comprised of data files and associated metadata schema. A record is always connected to one scientific community which has the role of curating and maintaining it.
4. **Metadata schema**: a set of record metadata fields and their constraints/rules/formats. A record contains a set of common metadata fields and a set of custom metadata blocks. This metadata is not free form, however, but is governed by static schemas; the common metadata schema is set by B2SHARE and defines a superset of Dublin Core elements, while the schema for the custom metadata block is specific to each community and can be customized by the community administrators. The schemas are formally defined in the JSON Schema format. A special HTTP API call is available for retrieving the JSON Schema of a record in a specific community. In order to be accepted, the records submitted to a community must conform to the schema required by the community.
5. **Root (generic) metadata schema**: a metadata schema applied to any record, i.e. common fixed metadata fields for all communities.  
6. **Community (custom) metadata schema**: custom metadata blocks, each block containing related metadata fields. 
7. **Record states**: a data record can exist in several states. 
8. **Record 'draft' state**: Immediately after creation a record enters the draft state. In this state the record is only accessible by its owner and can be freely modified: its metadata can be changed and files can be uploaded into or removed from it. 
9. **Record 'published' state**: a draft can be published at any time, and through this action it changes its state from 'draft' to 'published', is assigned Persistent Identifiers (PID), and becomes publicly accessible. The list of files in a published record cannot be changed.

To achieve the aforementioned goal, it is required to extend B2SHARE service, accommodating the 4 layers of FDP metadata:
* **L1. Metadata about the data repository**: the data repository should be “fixed” as B2SHARE (EUDAT) website, thus, the fields should be incorporated for an unique instance, being configurable by the administrator, thus, this metadata can be stored in a configuration file.
* **L2. Metadata about the catalog/groups of datasets**: the catalog of datasets can be mapped to the communities of B2SHARE. Therefore, the CRUD operations of these metadata must use the same approach of the CRUD of communities (B2SHARE).
* **L3. Metadata about the datasets**: the dataset concept from FDP can be mapped to the records registered within B2SHARE. Therefore, the CRUD operations of these metadata must use the same approach of the CRUD of records (B2SHARE).
* **L4. Metadata about the dataset’s distributions**: different concrete serialization for the same datasets, e.g., XML, CSV, Excel, relational database, etc. In B2SHARE these metadata is reflected by the files uploaded within a record. Therefore, the CRUD operations of these metadata must use the same approach of the CRUD of files (B2SHARE). 

**Obs.:** The analysis was performed from Jun/2017 to Aug/2017, which included the system analysis, detailing of requirements, scope and study of the solution considering the available resources.

## Solution architecture
The solution is inspired in the research on model-driven engineering (MDE) and semantic translations. MDE transformations are illustrated in the figure below, from Brambilla book.

![B2SHARE entities ("concepts")](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/mde_transformations_bambrilla.png) 

**Semantic translation**: “process of changing the underlying semantics of a piece of knowledge. Given some information described semantically, in terms of a source ontology, it is transformed into information described in terms of a target ontology” [6]

Although B2SHARE does not provide an ontology, we consider its metadata model as a "piece of knowledge". Therefore, the solution is the implementation of translations from B2SHARE REST API resources (source) to FDP levels (target) to be executed at runtime as a proxy of B2SHARE REST API. The communication diagram illustrating the translation of the third level of FDP, the data repository itself. The user accesses B2SHARE-FAIR REST API, which makes a synchronous call to B2SHARE REST API and transforms the data received (as JSON) to JSON-LD, providing data semantically enriched. 

![B2SHARE entities ("concepts")](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/communication_diagram.png) 

The solution is implemented through GET endpoints, illustrated in figure below. 
>> FDP level 1 (data repository) is implemented through `/fdp/`, which makes synchronous call to `/api/` resource. 
>> FDP level 2 (catalog) is implemented through `/catalogs/`, which makes synchronous call to `/communities/` resource. 
>> FDP level 3 (dataset) is implemented through `/datasets/`, which makes synchronous call to `/records/` resource. 
>> FDP level 4 (distribution) is implemented through `/distributions/`, which makes synchronous call to `/files/` resource.
 
![B2SHARE entities ("concepts")](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/components_diagram.png) 

A methodology based on MDE is adopted to design the translations as a set of mappings. The image below shows the design of the mappings of FDP level 2 (catalog), where each metadata field of the source is analyzed and an is used to find an equivalent ontology property, either in FDP specifications or other standardized ontologies or a proprietary well founded ontology.
 
![B2SHARE entities ("concepts")](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/translations_level2.png) 

The implementation technology for the POC was chosen according to prior knowledge in libraries for JSON and JSON-LD from different languages and the underlying technology of B2SHARE REST API. Python 3 and PyLD [7] were chosen for this POC.

## Code structure

* `B2SHARE-FAIR/src/fair/` contains the models that represent input data and the translation functions.
* `B2SHARE-FAIR/src/mapper/` contains the mapper from JSON to base models.
* `B2SHARE-FAIR/src/proxy/` contains the application endpoints and resources.
* `B2SHARE-FAIR/ontologies/` contains the B2SHARE ontology developed with the predicates (properties) that we considered specific of B2SHARE service.

The `/fair/`, `/mapper/`, `/proxy/` are the required sources to execute the POC. Each of these has a `/tests/` sub-folder that can be executed through `pytest` command.

****Obs.:**** the translations serializing the data in JSON-LD are implemented in `B2SHARE-FAIR/src/fair/translators.py`

## Deployment
This solution was developed and tested in a server Ubuntu 16 and Python 3.5.2. 
The requirements for deployment are in: https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/requirements.txt

To start the API: `gunicorn proxy.app:api`

## Validation

The functional validation was done by making a call to each endpoint considering data test from the B2SHARE test environment (data available on 23-02-2018):
https://trng-b2share.eudat.eu/api/

**Results of B2SHARE-FAIR REST API functional tests:**

**1. FDP (level 1): data repository**
http://localhost:8000/fdp/

```json
{
	"r3d:startDate": "01/01/2016",
	"b2:b2note_url": "https://b2note.bsc.es/interface_main.html",
	"@context": {
		"r3d": "http://www.re3data.org/schema/3-0/",
		"foaf": "http://xmlns.com/foaf/",
		"dcat": "http://www.w3.org/ns/dcat#",
		"rdfs": "http://www.w3.org/2000/01/rdf-schema/",
		"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
		"lang": "http://id.loc.gov/vocabulary/iso639-1/",
		"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o/",
		"owl": "http://www.w3.org/2002/07/owl#",
		"b2": "https://b2share.eudat.eu/ontology/b2share/",
		"xsd": "http://www.w3.org/2001/XMLSchema#",
		"dct": "http://purl.org/dc/terms/"
	},
	"@type": "r3d:Repository",
	"r3d:repositoryIdentifier": "https://trng-b2share.eudat.eu/fdp-repositoryID",
	"dct:publisher": "SURFsara",
	"b2:b2access_registration_link": "https://b2access.eudat.eu/",
	"b2:site_function": "trng",
	"b2:terms_of_use_link": "http://hdl.handle.net/11304/e43b2e3f-83c5-4e3f-b8b7-18d38d37a6cd",
	"@id": "https://trng-b2share.eudat.eu/",
	"dct:hasVersion": "2.1.1",
	"r3d:institution": "SURFsara",
	"r3d:institutionCountry": "The Netherlands",
	"dct:description": "The EUDAT B2SHARE data repository as a web application",
	"fdp:metadataIssued": "01/01/2016",
	"b2:training_site_link": "",
	"dct:identifier": "https://trng-b2share.eudat.eu/",
	"fdp:metadataModified": "23/02/2018",
	"fdp:metadataIdentifier": "https://trng-b2share.eudat.eu/fdp-metadataID",
	"dct:title": "EUDAT B2SHARE data repository",
	"r3d:lastUpdate": "23/02/2018",
	"rdfs:label": "EUDAT B2SHARE data repository"
}
```
https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/src/fair/tests/data/fdp_l1_fdp.json

**2. Catalogs (level 2): catalogs**
http://localhost:8000/catalogs/

```json
[
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/c4234f93-da96-4d2f-a2c8-fa83d0775212",
		"foaf:logo": "/img/communities/aalto.jpg",
		"dct:description": "Aalto University",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "c4234f93-da96-4d2f-a2c8-fa83d0775212",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"Aalto\"",
			"@id": "com:c4234f93da964d2fa2c8fa83d0775212:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 2,
			"dct:title": "com:c4234f93da964d2fa2c8fa83d0775212:member"
		},
		"dct:title": "Aalto",
		"b2:restricted_submission": true,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"Aalto\"",
			"@id": "com:c4234f93da964d2fa2c8fa83d0775212:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 1,
			"dct:title": "com:c4234f93da964d2fa2c8fa83d0775212:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/99916f6f-9a2c-4feb-a342-6552ac7f1529",
		"foaf:logo": "/img/communities/bbmri.png",
		"dct:description": "Biomedical Research.",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "99916f6f-9a2c-4feb-a342-6552ac7f1529",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"BBMRI\"",
			"@id": "com:99916f6f9a2c4feba3426552ac7f1529:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 4,
			"dct:title": "com:99916f6f9a2c4feba3426552ac7f1529:member"
		},
		"dct:title": "BBMRI",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"BBMRI\"",
			"@id": "com:99916f6f9a2c4feba3426552ac7f1529:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 3,
			"dct:title": "com:99916f6f9a2c4feba3426552ac7f1529:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/0afede87-2bf2-4d89-867e-d2ee57251c62",
		"foaf:logo": "/img/communities/clarin.png",
		"dct:description": "Linguistic data",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "0afede87-2bf2-4d89-867e-d2ee57251c62",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"CLARIN\"",
			"@id": "com:0afede872bf24d89867ed2ee57251c62:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 6,
			"dct:title": "com:0afede872bf24d89867ed2ee57251c62:member"
		},
		"dct:title": "CLARIN",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"CLARIN\"",
			"@id": "com:0afede872bf24d89867ed2ee57251c62:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 5,
			"dct:title": "com:0afede872bf24d89867ed2ee57251c62:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/94a9567e-2fba-4677-8fde-a8b68bdb63e8",
		"foaf:logo": "/img/communities/drihm.png",
		"dct:description": "Meteorology and climate data.",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "94a9567e-2fba-4677-8fde-a8b68bdb63e8",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"DRIHM\"",
			"@id": "com:94a9567e2fba46778fdea8b68bdb63e8:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 8,
			"dct:title": "com:94a9567e2fba46778fdea8b68bdb63e8:member"
		},
		"dct:title": "DRIHM",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"DRIHM\"",
			"@id": "com:94a9567e2fba46778fdea8b68bdb63e8:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 7,
			"dct:title": "com:94a9567e2fba46778fdea8b68bdb63e8:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/b344f92a-cd0e-4e4c-aa09-28b5f95f7e41",
		"foaf:logo": "/img/communities/eiscat.png",
		"dct:description": "Incoherent scatter radar data",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "b344f92a-cd0e-4e4c-aa09-28b5f95f7e41",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"EISCAT\"",
			"@id": "com:b344f92acd0e4e4caa0928b5f95f7e41:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 10,
			"dct:title": "com:b344f92acd0e4e4caa0928b5f95f7e41:member"
		},
		"dct:title": "EISCAT",
		"b2:restricted_submission": true,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"EISCAT\"",
			"@id": "com:b344f92acd0e4e4caa0928b5f95f7e41:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 9,
			"dct:title": "com:b344f92acd0e4e4caa0928b5f95f7e41:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"foaf:logo": "/img/communities/eudat.png",
		"dct:description": "The big Eudat community. Use this community if no other is suited for you",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"EUDAT\"",
			"@id": "com:e9b9792e79fb4b07b6b4b9c2bd06d095:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 12,
			"dct:title": "com:e9b9792e79fb4b07b6b4b9c2bd06d095:member"
		},
		"dct:title": "EUDAT",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"EUDAT\"",
			"@id": "com:e9b9792e79fb4b07b6b4b9c2bd06d095:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 11,
			"dct:title": "com:e9b9792e79fb4b07b6b4b9c2bd06d095:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/893fad89-dc4a-4f1b-a9ba-4240aa18e12b",
		"foaf:logo": "/img/communities/euon.png",
		"dct:description": "Ontological data.",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "893fad89-dc4a-4f1b-a9ba-4240aa18e12b",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"EUON\"",
			"@id": "com:893fad89dc4a4f1ba9ba4240aa18e12b:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 14,
			"dct:title": "com:893fad89dc4a4f1ba9ba4240aa18e12b:member"
		},
		"dct:title": "EUON",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"EUON\"",
			"@id": "com:893fad89dc4a4f1ba9ba4240aa18e12b:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 13,
			"dct:title": "com:893fad89dc4a4f1ba9ba4240aa18e12b:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/867c4e67-9227-4b6f-8595-c97d37e9de61",
		"foaf:logo": "/img/communities/gbif.png",
		"dct:description": "Biodiversity data.",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "867c4e67-9227-4b6f-8595-c97d37e9de61",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"GBIF\"",
			"@id": "com:867c4e6792274b6f8595c97d37e9de61:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 16,
			"dct:title": "com:867c4e6792274b6f8595c97d37e9de61:member"
		},
		"dct:title": "GBIF",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"GBIF\"",
			"@id": "com:867c4e6792274b6f8595c97d37e9de61:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 15,
			"dct:title": "com:867c4e6792274b6f8595c97d37e9de61:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/d952913c-451e-4b5c-817e-d578dc8a4469",
		"foaf:logo": "/img/communities/lter.jpg",
		"dct:description": "Long-Term Ecosystem Research in Europe",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "d952913c-451e-4b5c-817e-d578dc8a4469",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"LTER\"",
			"@id": "com:d952913c451e4b5c817ed578dc8a4469:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 18,
			"dct:title": "com:d952913c451e4b5c817ed578dc8a4469:member"
		},
		"dct:title": "LTER",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"LTER\"",
			"@id": "com:d952913c451e4b5c817ed578dc8a4469:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 17,
			"dct:title": "com:d952913c451e4b5c817ed578dc8a4469:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/4ba7c0fd-1435-4313-9c13-4d888d60321a",
		"foaf:logo": "/img/communities/nrm.png",
		"dct:description": "Herbarium data.",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "4ba7c0fd-1435-4313-9c13-4d888d60321a",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"NRM\"",
			"@id": "com:4ba7c0fd143543139c134d888d60321a:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 20,
			"dct:title": "com:4ba7c0fd143543139c134d888d60321a:member"
		},
		"dct:title": "NRM",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"NRM\"",
			"@id": "com:4ba7c0fd143543139c134d888d60321a:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 19,
			"dct:title": "com:4ba7c0fd143543139c134d888d60321a:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/8d963a29-5e19-492b-8cfe-97da4f54fad2",
		"foaf:logo": "/img/communities/rda.png",
		"dct:description": "Research Data Alliance",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "8d963a29-5e19-492b-8cfe-97da4f54fad2",
		"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"RDA\"",
			"@id": "com:8d963a295e19492b8cfe97da4f54fad2:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 22,
			"dct:title": "com:8d963a295e19492b8cfe97da4f54fad2:member"
		},
		"dct:title": "RDA",
		"b2:restricted_submission": true,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"RDA\"",
			"@id": "com:8d963a295e19492b8cfe97da4f54fad2:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 21,
			"dct:title": "com:8d963a295e19492b8cfe97da4f54fad2:admin"
		},
		"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/0c97d6d2-88da-473a-8d30-2f4e730ed4a2",
		"foaf:logo": "/img/communities/epos.png",
		"dct:description": "European Plate Observing System",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "0c97d6d2-88da-473a-8d30-2f4e730ed4a2",
		"dct:modified": "Tue, 09 May 2017 13:45:39 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"EPOS\"",
			"@id": "com:0c97d6d288da473a8d302f4e730ed4a2:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 24,
			"dct:title": "com:0c97d6d288da473a8d302f4e730ed4a2:member"
		},
		"dct:title": "EPOS",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"EPOS\"",
			"@id": "com:0c97d6d288da473a8d302f4e730ed4a2:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 23,
			"dct:title": "com:0c97d6d288da473a8d302f4e730ed4a2:admin"
		},
		"dct:issued": "Tue, 09 May 2017 13:45:39 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/3b04f6f0-f52c-42c6-ba02-db7a8d68aea6",
		"foaf:logo": "/img/communities/workflow.png",
		"dct:description": "Test community for publication_workflow",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "3b04f6f0-f52c-42c6-ba02-db7a8d68aea6",
		"dct:modified": "Tue, 31 Oct 2017 10:45:06 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"workflow\"",
			"@id": "com:3b04f6f0f52c42c6ba02db7a8d68aea6:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 26,
			"dct:title": "com:3b04f6f0f52c42c6ba02db7a8d68aea6:member"
		},
		"dct:title": "workflow",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"workflow\"",
			"@id": "com:3b04f6f0f52c42c6ba02db7a8d68aea6:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 25,
			"dct:title": "com:3b04f6f0f52c42c6ba02db7a8d68aea6:admin"
		},
		"dct:issued": "Tue, 31 Oct 2017 10:45:06 GMT"
	},
	{
		"@id": "https://trng-b2share.eudat.eu/api/communities/2854dbc2-59d7-4d6b-bdbd-a7bee231c7f0",
		"foaf:logo": "/img/communities/liferespira.png",
		"dct:description": "Urban air quality data",
		"@context": {
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"foaf": "http://xmlns.com/foaf/",
			"dcat": "http://www.w3.org/ns/dcat#",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dct": "http://purl.org/dc/terms/",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"pro": "http://purl.org/spar/pro/"
		},
		"b2:publication_workflow": "direct_publish",
		"dct:identifier": "2854dbc2-59d7-4d6b-bdbd-a7bee231c7f0",
		"dct:modified": "Wed, 10 Jan 2018 14:02:31 GMT",
		"@type": "dcat:Catalog",
		"b2:MemberRole": {
			"dct:description": "Member role of the community \"LIFE+RESPIRA\"",
			"@id": "com:2854dbc259d74d6bbdbda7bee231c7f0:member",
			"@type": "pro:PublishingRole",
			"dct:identifier": 28,
			"dct:title": "com:2854dbc259d74d6bbdbda7bee231c7f0:member"
		},
		"dct:title": "LIFE+RESPIRA",
		"b2:restricted_submission": false,
		"b2:AdminRole": {
			"dct:description": "Admin role of the community \"LIFE+RESPIRA\"",
			"@id": "com:2854dbc259d74d6bbdbda7bee231c7f0:admin",
			"@type": "pro:PublishingRole",
			"dct:identifier": 27,
			"dct:title": "com:2854dbc259d74d6bbdbda7bee231c7f0:admin"
		},
		"dct:issued": "Wed, 10 Jan 2018 14:02:31 GMT"
	}
]
```
https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/src/fair/tests/data/fdp_l2_catalogs.json

**3. Catalog (level 2): catalog**
http://localhost:8000/catalogs/c4234f93-da96-4d2f-a2c8-fa83d0775212

```json
{
	"@id": "https://trng-b2share.eudat.eu/api/communities/c4234f93-da96-4d2f-a2c8-fa83d0775212",
	"foaf:logo": "/img/communities/aalto.jpg",
	"dct:description": "Aalto University",
	"@context": {
		"b2": "https://b2share.eudat.eu/ontology/b2share/",
		"foaf": "http://xmlns.com/foaf/",
		"dcat": "http://www.w3.org/ns/dcat#",
		"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
		"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
		"lang": "http://id.loc.gov/vocabulary/iso639-1/",
		"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
		"owl": "http://www.w3.org/2002/07/owl#",
		"dct": "http://purl.org/dc/terms/",
		"xsd": "http://www.w3.org/2001/XMLSchema#",
		"pro": "http://purl.org/spar/pro/"
	},
	"b2:publication_workflow": "direct_publish",
	"dct:identifier": "c4234f93-da96-4d2f-a2c8-fa83d0775212",
	"dct:modified": "Wed, 21 Dec 2016 08:57:40 GMT",
	"@type": "dcat:Catalog",
	"b2:MemberRole": {
		"dct:description": "Member role of the community \"Aalto\"",
		"@id": "com:c4234f93da964d2fa2c8fa83d0775212:member",
		"@type": "pro:PublishingRole",
		"dct:identifier": 2,
		"dct:title": "com:c4234f93da964d2fa2c8fa83d0775212:member"
	},
	"dct:title": "Aalto",
	"b2:restricted_submission": true,
	"b2:AdminRole": {
		"dct:description": "Admin role of the community \"Aalto\"",
		"@id": "com:c4234f93da964d2fa2c8fa83d0775212:admin",
		"@type": "pro:PublishingRole",
		"dct:identifier": 1,
		"dct:title": "com:c4234f93da964d2fa2c8fa83d0775212:admin"
	},
	"dct:issued": "Wed, 21 Dec 2016 08:57:40 GMT"
}
```
https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/src/fair/tests/data/fdp_l2_catalog_c4234f93-da96-4d2f-a2c8-fa83d0775212.json

**4. Datasets (level 3): datasets with query string**
http://localhost:8000/datasets/?page=1&q=test&size=10&sort=mostrecent&community:c4234f93-da96-4d2f-a2c8-fa83d0775212

```json
[
	{
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-02-21T09:03:06.085923+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/records/5357770a5412453785fff358596a47c4",
		"dct:modified": "2018-02-21T09:03:06.085932+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/ea76492d-c113-4e15-a232-7415affb9dfc",
		"b2:hasDistributions": [
			{
				"dcat:distribution": "29f558ca-bffa-4be8-bf03-5e0ce405f48d"
			},
			{
				"dcat:distribution": "c07ad375-dee8-4859-86a4-c5ecbb272d00"
			}
		],
		"b2:hasThemes": [],
		"@type": "dcat:Dataset",
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"b2:hasDescriptions": [],
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-02-21T09:00:43.616327+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/records/73fdfca7f0fb4257a394e6a5ce1ab553",
		"dct:modified": "2018-02-21T09:00:43.616336+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/be2e5420-204b-4498-bb89-014a19b03a9d",
		"b2:hasDistributions": {
			"dcat:distribution": "c4c701c7-dca9-48be-8e8c-de9813498ba1"
		},
		"b2:hasThemes": [],
		"@type": "dcat:Dataset",
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"b2:hasDescriptions": [],
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:modified": "2018-02-20T13:58:27.115806+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2",
		"dct:license": "Creative Commons Attribution-NoDerivs (CC-BY-ND)",
		"@id": "https://trng-b2share.eudat.eu/api/records/1de2fed054f14efcbb1a9d68ef4e1878",
		"b2:hasDescriptions": {
			"dct:description": "landcover data for EMEP. Test files."
		},
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-02-20T13:58:27.115798+00:00",
		"@type": "dcat:Dataset",
		"b2:hasThemes": {
			"dcat:theme": "EMEP"
		},
		"b2:hasDistributions": [
			{
				"dcat:distribution": "4665e237-0736-4753-a741-d6021aca646b"
			},
			{
				"dcat:distribution": "c1eaf59c-b6ee-4347-8fd4-d46e0a80b809"
			},
			{
				"dcat:distribution": "881e8d8a-ece5-4d28-bb5a-0f3f28a0e189"
			},
			{
				"dcat:distribution": "5b2bb25f-fe63-4b7e-b687-a1d44e1628d3"
			}
		],
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-02-20T09:36:04.458381+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/records/b858d32145874c3dbb43e181b5001dd5",
		"dct:modified": "2018-02-20T09:36:04.458390+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/02af7600-a8da-4c51-b756-93e177d34848",
		"b2:hasDistributions": {
			"dcat:distribution": "74187ac4-7b69-4521-a63c-622d9f585661"
		},
		"b2:hasThemes": [],
		"@type": "dcat:Dataset",
		"b2:hasCommunity": "d952913c-451e-4b5c-817e-d578dc8a4469",
		"b2:hasDescriptions": {
			"dct:description": "test"
		},
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:modified": "2018-01-31T16:15:15.079763+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/72d97295-d724-4155-b985-991bfeb8bbc0",
		"dct:license": "Creative Commons Attribution-NonCommercial-ShareAlike (CC-BY-NC-SA)",
		"@id": "https://trng-b2share.eudat.eu/api/records/c9bef98b25d04b1487924c2a66ff167d",
		"b2:hasDescriptions": {
			"dct:description": "Some descriptions"
		},
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-01-31T16:15:15.079753+00:00",
		"@type": "dcat:Dataset",
		"b2:hasThemes": {
			"dcat:theme": "thermoconvection"
		},
		"b2:hasDistributions": [
			{
				"dcat:distribution": "1148097a-eb6a-4096-a0ac-fc0286fe498f"
			},
			{
				"dcat:distribution": "9f9cf9eb-a2ee-4a64-ab97-21c23db8501e"
			}
		],
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:modified": "2018-01-30T16:51:08.668561+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/a9add258-4f55-47a0-bce1-28dd4452ab79",
		"dct:license": "Creative Commons Attribution-NonCommercial-ShareAlike (CC-BY-NC-SA)",
		"@id": "https://trng-b2share.eudat.eu/api/records/616fe20b23d34a51ba8f88a672eb334f",
		"b2:hasDescriptions": {
			"dct:description": "B2 Services suite diagram"
		},
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-01-30T16:51:08.668552+00:00",
		"@type": "dcat:Dataset",
		"b2:hasThemes": [],
		"b2:hasDistributions": [
			{
				"dcat:distribution": "d96cc6fc-c5f2-4a72-8d95-ac05dcd6022d"
			},
			{
				"dcat:distribution": "0939afdf-ba9e-4745-8afc-f85b240bd351"
			}
		],
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:publisher": "http://dendro.fe.up.pt",
		"dct:modified": "2018-01-29T11:26:42.092962+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/14402411-2e57-4d91-9cce-d1d0422b26c2",
		"@id": "https://trng-b2share.eudat.eu/api/records/f27bcf0813c74d74add2cb0bc114526f",
		"b2:hasDescriptions": {
			"dct:description": "a description here"
		},
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-01-29T11:26:42.092951+00:00",
		"@type": "dcat:Dataset",
		"dct:language": "en",
		"b2:hasThemes": [],
		"b2:hasDistributions": [
			{
				"dcat:distribution": "79a71902-f559-49d6-9093-69cabdfba80b"
			},
			{
				"dcat:distribution": "74c62cfb-3700-4050-8d24-b94c44973eb9"
			},
			{
				"dcat:distribution": "18cb19e8-6d57-4fb4-8ac3-e969c6a80cd2"
			},
			{
				"dcat:distribution": "bd752617-ecc5-40b9-87a2-9d2acb99754a"
			},
			{
				"dcat:distribution": "acfcb70c-493c-474c-ae4a-b340e3c9b28a"
			}
		],
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-01-24T12:03:39.776646+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/records/a2d05b21992647b3b595c1e0c1a96294",
		"dct:modified": "2018-01-24T12:03:39.776655+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/f57d5548-02d3-4d97-8b00-155f34296914",
		"b2:hasDistributions": [
			{
				"dcat:distribution": "2ebca57a-ff48-4741-bad7-b767aa02611b"
			},
			{
				"dcat:distribution": "781953f6-1308-4dd1-9d8d-dfd3d19fb0fa"
			}
		],
		"b2:hasThemes": [],
		"@type": "dcat:Dataset",
		"b2:hasCommunity": "99916f6f-9a2c-4feb-a342-6552ac7f1529",
		"b2:hasDescriptions": {
			"dct:description": "some description"
		},
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-01-24T11:07:26.675686+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/records/333fdcf65dcc48bdafbe59154b1f0122",
		"dct:modified": "2018-01-24T11:07:26.675695+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/c458cd2e-76e5-42e9-83b5-5a799c1222ab",
		"b2:hasDistributions": {
			"dcat:distribution": "fab5d1cd-ae69-45d5-95cc-b7c552156043"
		},
		"b2:hasThemes": [],
		"@type": "dcat:Dataset",
		"b2:hasCommunity": "99916f6f-9a2c-4feb-a342-6552ac7f1529",
		"b2:hasDescriptions": [],
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	},
	{
		"dct:publisher": "http://dendro.fe.up.pt",
		"dct:modified": "2018-01-23T19:49:02.153835+00:00",
		"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/1fd8c90f-5183-44bf-89b1-d6560113e54f",
		"@id": "https://trng-b2share.eudat.eu/api/records/b7f0ed72775b4e8ba0192e01b35ae2eb",
		"b2:hasDescriptions": {
			"dct:description": "a description "
		},
		"dct:identifier": "dataRecord",
		"dct:issued": "2018-01-23T19:49:02.153824+00:00",
		"@type": "dcat:Dataset",
		"dct:language": "en",
		"b2:hasThemes": [],
		"b2:hasDistributions": [
			{
				"dcat:distribution": "337a8a58-cdde-420a-bd7d-6d605467bce5"
			},
			{
				"dcat:distribution": "0f91e91f-cae2-4d1c-83b3-83b6ed5d8134"
			},
			{
				"dcat:distribution": "6edea80c-3c3e-40fd-9ce5-b0d7f89b0fa0"
			},
			{
				"dcat:distribution": "efd6de30-eadb-4d48-ae12-0c8fe1ea51b9"
			}
		],
		"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat/"
		}
	}
]
```
https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/src/fair/tests/data/fdp_l3_datasets_querystring_test_page_1_size_10.json

**5. Datasets (level 3): dataset**
http://localhost:8000/datasets/1de2fed054f14efcbb1a9d68ef4e1878

```json
{
	"dct:modified": "2018-02-20T13:58:27.115806+00:00",
	"b2:hasDistributionsLink": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2",
	"dct:license": "Creative Commons Attribution-NoDerivs (CC-BY-ND)",
	"@id": "https://trng-b2share.eudat.eu/api/records/1de2fed054f14efcbb1a9d68ef4e1878",
	"b2:hasDescriptions": {
		"dct:description": "landcover data for EMEP. Test files."
	},
	"dct:identifier": "dataRecord",
	"dct:issued": "2018-02-20T13:58:27.115798+00:00",
	"@type": "dcat:Dataset",
	"b2:hasThemes": {
		"dcat:theme": "EMEP"
	},
	"b2:hasDistributions": [
		{
			"dcat:distribution": "4665e237-0736-4753-a741-d6021aca646b"
		},
		{
			"dcat:distribution": "c1eaf59c-b6ee-4347-8fd4-d46e0a80b809"
		},
		{
			"dcat:distribution": "881e8d8a-ece5-4d28-bb5a-0f3f28a0e189"
		},
		{
			"dcat:distribution": "5b2bb25f-fe63-4b7e-b687-a1d44e1628d3"
		}
	],
	"b2:hasCommunity": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095",
	"@context": {
		"lang": "http://id.loc.gov/vocabulary/iso639-1/",
		"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
		"xsd": "http://www.w3.org/2001/XMLSchema#",
		"dct": "http://purl.org/dc/terms/",
		"foaf": "http://xmlns.com/foaf/",
		"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
		"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
		"b2": "https://b2share.eudat.eu/ontology/b2share/",
		"owl": "http://www.w3.org/2002/07/owl#",
		"dcat": "http://www.w3.org/ns/dcat/"
	}
}
```
https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/src/fair/tests/data/fdp_l3_dataset_1de2fed054f14efcbb1a9d68ef4e1878.json

**6. Distributions (level 4): distributions (versions of a file)**
http://localhost:8000/distributions/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2

```json
[
	{
		"dct:issued": "2018-02-20T13:58:27.035754+00:00",
		"@type": "dcat:Distribution",
		"dct:hasVersion": "4665e237-0736-4753-a741-d6021aca646b",
		"dct:title": "emepGLC01.nc",
		"dct:modified": "2018-02-20T13:58:27.040867+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2/emepGLC01.nc",
		"dct:versionOf": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat#"
		}
	},
	{
		"dct:issued": "2018-02-20T13:58:27.047180+00:00",
		"@type": "dcat:Distribution",
		"dct:hasVersion": "c1eaf59c-b6ee-4347-8fd4-d46e0a80b809",
		"dct:title": "glc2000xCLMf18.nc",
		"dct:modified": "2018-02-20T13:58:27.052225+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2/glc2000xCLMf18.nc",
		"dct:versionOf": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat#"
		}
	},
	{
		"dct:issued": "2018-02-20T13:58:27.058480+00:00",
		"@type": "dcat:Distribution",
		"dct:hasVersion": "881e8d8a-ece5-4d28-bb5a-0f3f28a0e189",
		"dct:title": "glcSimple01degF18.nc",
		"dct:modified": "2018-02-20T13:58:27.063534+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2/glcSimple01degF18.nc",
		"dct:versionOf": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat#"
		}
	},
	{
		"dct:issued": "2018-02-20T13:58:27.069858+00:00",
		"@type": "dcat:Distribution",
		"dct:hasVersion": "5b2bb25f-fe63-4b7e-b687-a1d44e1628d3",
		"dct:title": "NCDUMP.emepGLC01",
		"dct:modified": "2018-02-20T13:58:27.074953+00:00",
		"@id": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2/NCDUMP.emepGLC01",
		"dct:versionOf": "https://trng-b2share.eudat.eu/api/files/3172cf1b-e4fb-42db-82c4-ea5aa04c84c2",
		"@context": {
			"lang": "http://id.loc.gov/vocabulary/iso639-1/",
			"rdfs": "http://www.w3.org/2000/01/rdf-schema#",
			"xsd": "http://www.w3.org/2001/XMLSchema#",
			"dct": "http://purl.org/dc/terms/",
			"foaf": "http://xmlns.com/foaf/",
			"fdp": "http://rdf.biosemantics.org/ontologies/fdp-o#",
			"rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
			"b2": "https://b2share.eudat.eu/ontology/b2share/",
			"owl": "http://www.w3.org/2002/07/owl#",
			"dcat": "http://www.w3.org/ns/dcat#"
		}
	}
]
```
https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/src/fair/tests/data/fdp_l4_distributions_3172cf1b-e4fb-42db-82c4-ea5aa04c84c2.json


**Performance analysis:**

Performance analysis of the total transaction time to access a resource, comparing the method call GET: 
**(A) B2SHARE-FAIR REST API resource x (B) BS2SHARE REST API resource (equivalent/mapped) **

1. (A) '/fdp/' ==> (B) '/api/' :`B2SHARE-FAIR/src/proxy/tests/test_fdp.py` 
2. (A) '/catalogs/' ==> (B) '/communities/' : `B2SHARE-FAIR/src/proxy/tests/test_communities.py`
3. (A) '/catalogs/{_id}' ==> (B) '/communities/{_id}'
4. (A) '/datasets/' ==> (B) '/records/'
5. (A) '/datasets/{_id}' ==> (B) '/records/{_id}'
6. (A) '/datasets/{_qs}' ==> (B) '/records/{_qs}'
7. (A) '/distributions/{_id}' ==> (B) '/files/{_id}'


> > Test cases compute the total time to access the resource 1000 times (consecutively):
1. One test case executing 10 calls for {10, 20, 30, 40, 50, 100} times. 
2. One test case executing 10 calls for {10, 20, 30, 40, 50, 100} times. 
3. Five test cases executing 10 calls for {10, 50, 100}: five communities pre-selected (list) 
4. One test case executing 10 calls for {10, 20, 30, 40, 50, 100} times.
5. Ten test cases: ten records pre-selected, varying the number of files and metadata descriptions
6. Two test cases: two query strings pre-selected
7. Ten test cases: ten files (buckets) pre-selected, varying the number of contents (versions)


> > Test data (input):
1. NA
2. NA
3. IDs: {c4234f93-da96-4d2f-a2c8-fa83d0775212, 99916f6f-9a2c-4feb-a342-6552ac7f1529, 0afede87-2bf2-4d89-867e-d2ee57251c62, 94a9567e-2fba-4677-8fde-a8b68bdb63e8, b344f92a-cd0e-4e4c-aa09-28b5f95f7e41 } 
4. NA
5. IDs: {7547be3d2e93445783c4d343e6cdd1c0, a11736ab1b174028a1bbedea63e84411, ea735c4786f24ad4974fd7a58a7edc41, 3cb79e246ee34b3e9faaa3408feaf89e, 277e0971184242b1a80f4182e2f18aca, b2246d077d3e4d9396a47393eb3ff952, ad7cb0926f234428a850164e569e8162, d3f5b834ce404c2db22e071f2a2b7c77, 7ab78a953116446a9a18d45f42ba86ef, 79e55266573546238e4c80e5233c2f68 }
6. QSs: { "?page=2&size=10&sort=mostrecent&q=test", "?page=1&size=10&sort=mostrecent&q=community:99916f6f-9a2c-4feb-a342-6552ac7f1529" }
7. ID: { "88699ea0-e199-43f7-8a16-d311ecfa02e1", "5c11832e-444d-4740-8bdc-1fb55d12eeef", "25486e34-4f9c-4605-b0a5-f5f7e48d11b2", "c89a695c-f4c7-4ee5-a4b0-eda2f79dbdd9", "940fa97e-9a79-4ec0-9327-8f6b0b504b41", "eb6ebb0f-6b33-4972-87dd-78e6e281d3b9", "f91a4583-6f7e-4e6a-9bde-c75a635a4cef", "9bd0a681-d93f-46f9-8b37-c67e6edee571", "2d3af417-0de0-4b88-86d9-320b2084a945", "d5001514-5f6f-47f5-8ec2-5ed8c3629b7f" }

### Results - total transaction time of FDP overhead:

**Test environment (I)**
* Test scripts: local VM Ubuntu 16, 4GB memory, 1 CPU, 64-bit
* B2SHARE-FAIR API: same above (together)
* B2SHARE API: https://trng-b2share.eudat.eu/

1. Min: 7.34%  |  Max: 11.71%
2. Min: 35.61%  |  Max: 42.35%
3. Average: (A) XXms ==> (B) YYms, difference = 
4. (A) XXms ==> (B) YYms, difference = 
5. Average: (A) XXms ==> (B) YYms, difference = 
6. Average: (A) XXms ==> (B) YYms, difference = 
7. Average: (A) XXms ==> (B) YYms, difference = 

<add bar graph: x = #test case; y = XXms; bar 1 (A), bar 2 (B)

**Obs.:** a threat to this validation observed in this scenario, which probably affected the results (for worst), is that both B2SHARE-FAIR REST API and the tests scripts were executed together in the same environment (VM described above).

## Conclusions and outcomes

The POC validated the efficacy of the approach, demonstrating how to enable B2SHARE data repository to be compliant with the FDP specification. Each requirement was addressed: 

**R1. Develop “non-intrusive” solution (decoupled to B2SHARE)**
> > No changes in B2SHARE code and/or data insertion were necessary. The REST APIs accomplished their role on enabling the integration of B2SHARE with B2SHARE-FAIR in a decoupled manner, following SOA 2.0 principles. 

**R2. Improve semantic interoperability of B2SHARE** 
> > The POC showed how data stored in B2SHARE can be annotated with metadata from diverse ontologies guided by the FDP specification and the creation of the B2SHARE ontology. Furthermore, the implementation of the REST API providing data following the JSON-LD syntax could enable the serialization of these ontologies (RDF). 

**R3. Identify mappings between B2SHARE and FDP **
> > The solution was inspired in the approaches of MDE transformation and semantic translation, which enable mappings between data representations. Therefore, prior knowledge in these researches supported the identification of mappings between B2SHARE REST API and FDP.  

Among the open issues discovered as outcome of this POC, we highlight:
*(1) Adopt a methodology to create the translations for the root and community schemas, i.e. for each metadata of the record level (FDP dataset):
*(a) Check FDP specification for an equivalent metadata;
*(b) If not found in the FDP spec, search standardized ontologies presenting equivalent metadata and chose one;
*(c) If not found, then create/extend an ontology with the metadata;
*(d) Validate the equivalence translation 

Example: in the message below, what would be an equivalent metadata for "open_access"?

     "metadata": {
          "$schema": "https://trng-b2share.eudat.eu/api/communities/e9b9792e-79fb-4b07-b6b4-b9c2bd06d095/schemas/0#/json_schema", 
          "DOI": "http://doi.org/XXXX/b2share.09f6c89f9af74bb5a5be9f75c35a3d63", 
          "community": "e9b9792e-79fb-4b07-b6b4-b9c2bd06d095", 
          "community_specific": {}, 
          "creators": [
            {
              "creator_name": "np"
            }
          ], 
          "descriptions": [
            {
              "description": "a description ", 
              "description_type": "Other"
            }
          ], 
          "ePIC_PID": "http://hdl.handle.net/0000/09f6c89f9af74bb5a5be9f75c35a3d63", 
          "language": "en", 
          "open_access": true, 
          "owners": [
            32
          ], 
          "publication_state": "published", 
          "publisher": "http://dendro.fe.up.pt", 
          "titles": [
            {
              "title": "this is another test project"
            }
          ]
        }, 
        "updated": "2018-01-23T15:19:58.378657+00:00"

Obs.1: Ontology-driven conceptual modeling can play a major role in this methodology, especially to support (c).
Obs.2: The process to change root (generic) and community (custom) metadata schemas in B2SHARE should be aligned with this methodology. Ideally, this process should be merged with this methodology.

* Discuss an approach to include FDP level 5
* Validate this POC:
(a) Insert diverse types of data from distinct domains;
(b) Execute the metrics evaluation;
(c) Validate accessibility of sensitive data ("A" from FAIR), e.g. patient data;

* Discuss if the Publishing Roles Ontology (PRO) [4] should play a role for the accessibility definition.

* Apply a caching approach on the proxy side to speed up the solution

## Main EUDAT resources
* B2SHARE API: https://B2SHARE.eudat.eu/help/api
* B2SHARE GitHub repository: https://github.com/EUDAT-B2SHARE/B2SHARE
* Deployment Training Module: https://github.com/EUDAT-Training/B2SHARE-Training/tree/devel/deploy
* B2SHARE install documentation ("demo" environment): https://github.com/EUDAT-B2SHARE/B2SHARE/blob/evolution/INSTALL.rst
* B2SHARE administration documentation: https://github.com/EUDAT-B2SHARE/B2SHARE/tree/evolution/docs
* B2FIND SEARCH API: https://eudat.eu/services/userdoc/B2FIND-usage
* B2FIND metadata ingestion code: https://github.com/EUDAT-B2FIND/md-ingestion
* B2FIND integration approach for new metadata: https://eudat.eu/services/userdoc/B2FIND-integration

## References
[1] https://eudat.eu/eudat-cdi

[2] https://www.eudat.eu/services/b2share

[3] https://github.com/DTL-FAIRData/FAIRDataPoint/wiki/FAIR-Data-Point-Specification

[4] https://ontouml.org/

[5] https://B2SHARE.eudat.eu/help/api

[6] Ganzha, M., et al. Streaming semantic translations. in 2017 21st International Conference on System Theory, Control and Computing (ICSTCC). 2017.

[7] https://github.com/digitalbazaar/pyld

[8] https://sparontologies.github.io/pro/current/pro.html