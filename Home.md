# POC: enabling B2SHARE to behave as a FAIR Data Point

## Project scope
This Figure illustrates the simplified lifecycle of EUDAT [1] data management approach supported by the FAIR data principles. The highlighted parts limit the scope of this project for B2SHARE service [2], fitting into: 
* (i) preserving data with metadata for interoperability and reuse; and 
* (ii) re-using data with metadata for findability.

![Scope](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/scope.png) 

## Project goal
The goal of B2SHARE-FAIR project is to enable EUDAT B2SHARE to be compliant to the FAIR Data Point (FDP) specification [3], i.e. enable B2SHARE to capture metadata as FDP by implementing a proxy of B2SHARE API interfaces. FDP metadata specification consists of 4 layers of metadata: 
* L1. Metadata about the data repository
* L2. Metadata about the catalog/groups of datasets
* L3. Metadata about the datasets
* L4. Metadata about the dataset’s distributions
 
The content of these metadata needs to be stored and, once having the metadata stored, the metadata needs to be exposed also according to FDP specification.

## Requirements
To achieve the aforementioned goal, it is required to extend B2SHARE service, accommodating the 4 layers of FDP metadata:
* L1. Metadata about the data repository: the data repository should be “fixed” as B2SHARE (EUDAT) website, thus, the fields should be incorporated for an unique instance, being configurable by the administrator, thus, this metadata can be stored in a configuration file.
* L2. Metadata about the catalog/groups of datasets: the catalog of datasets can be mapped to the communities of B2SHARE. Therefore, the CRUD operations of these metadata must use the same approach of the CRUD of communities (B2SHARE).
* L3. Metadata about the datasets: the dataset concept from FDP can be mapped to the records registered within B2SHARE. Therefore, the CRUD operations of these metadata must use the same approach of the CRUD of records (B2SHARE).
* L4. Metadata about the dataset’s distributions: different concrete serialization for the same datasets, e.g., XML, CSV, Excel, relational database, etc. In B2SHARE these metadata is reflected by the files uploaded within a record. Therefore, the CRUD operations of these metadata must use the same approach of the CRUD of files (B2SHARE). 

An ontological analysis of B2SHARE service was performed and the main parts of the conceptual model are illustrated below:
* B2SHARE information system:
![B2SHARE information system](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/conceptualmodel_B2SHARE_system.png) 

* B2SHARE entities:
![B2SHARE entities ("concepts")](https://github.com/jonimoreira/B2SHARE-FAIR/blob/master/docs/conceptualmodel_B2SHARE_entities.png) 

Obs.: The ontological language OntoUML, the language of the Unified Foundational Ontology (UFO), was used.

## Solution architecture

## Code structure

## Conclusions and outcomes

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
[1] 
[2] https://www.eudat.eu/services/b2share
[3] https://github.com/DTL-FAIRData/FAIRDataPoint/wiki/FAIR-Data-Point-Specification
[4] https://sparontologies.github.io/pro/current/pro.html