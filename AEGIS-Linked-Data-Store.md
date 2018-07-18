# Introduction

* The AEGIS Linked Data Store is composed out of two main components
  * Fuseki Triplestore for stroing the metadata as RDF
  * Metadata Service for conveniently manageing the metadata

# Deployment

* Currently on-premise deployment is not available, but will be soon

# API (Metadata Service)

* An OpenAPI documentation can be found here: https://github.com/aegisbigdata/documentation/blob/master/api/metadata-service.yml
* A rendered version is available here: http://aegis-metadata.fokus.fraunhofer.de/assets/docu/index.html

# API (Fuseki)

* SPARQL 1.1 Protocol - https://www.w3.org/TR/sparql11-protocol/
* SPARQL 1.1 Graph Store HTTP Protocol - https://www.w3.org/TR/sparql11-http-rdf-update/

# Usage

## Via the Metadata Service (recommended)

* Use the RESTful-API as documented in the API specifications
* E.g. http://aegis-metadata.fokus.fraunhofer.de/api/datasets/austria

## Via the Triplestore (for experts only)

* Use the frontend: http://aegis-store.fokus.fraunhofer.de/
* API endpoints:
  * Graph Store Protocol: http://aegis-store.fokus.fraunhofer.de/ds/data 
  * Graph Store Protocol (Read): http://aegis-store.fokus.fraunhofer.de/ds/get 
  * SPARQL Query: http://aegis-store.fokus.fraunhofer.de/ds/query 
  * SPARQL Update: http://aegis-store.fokus.fraunhofer.de/ds/update 


