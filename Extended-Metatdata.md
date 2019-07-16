# Introduction

The AEGIS platform allows the creation of extended metadata in the form of Linked Data for each of the entities project, dataset and file. The metadata can be used for rich semantic queries and within the AEGIS tools. The metadata is stored in a triplestore and can be accessed via SPARQL or a RESTful API.

- SPARQL: https://platform.aegis-bigdata.eu/hopsworks-api/virtuoso/sparql/
- RESTful API: https://platform.aegis-bigdata.eu/hopsworks-api/aegis-metadata/

## Metadata for Projects


![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/project-metadata.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/project-jsonld.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-rc.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-metadata.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-metadata-view.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-metadata-trans.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-rc.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-linda.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-metadata.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-turtle.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/metadata-search.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/sparql.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/sparql-result.png)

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

# Data Annotator
* The Data Annotator is available from the AEGIS platform frontend
* It allows the creation of expressive metadata for projects, data sets and files
* The metadata is stored in the AEGIS Linked Data Store

## Access
* The Data Annotator can be accessed via the context menu by clicking on "Add extended metadata"

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/annotator-screenshots/annotator1.png)
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/annotator-screenshots/annotator3.png)

## Creating
* Depending on the content type a fitting metadata form is presented. 
* Form for a data set:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/annotator-screenshots/annotator2.png)
* Form for tabular file:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/annotator-screenshots/annotator4.png)
 
## Editing

* Not available yet


# Data Harvester
* Coming soon....


