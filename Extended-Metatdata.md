# Introduction

The AEGIS platform allows the creation of extended metadata in the form of Linked Data for each of the entities project, dataset and file. The metadata can be used for rich semantic queries and within the AEGIS tools. The metadata is stored in a triplestore and can be accessed via SPARQL or a RESTful API.

- SPARQL: https://platform.aegis-bigdata.eu/hopsworks-api/virtuoso/sparql/
- RESTful API: https://platform.aegis-bigdata.eu/hopsworks-api/aegis-metadata/

## Metadata for Projects

- Metadata for a project can be added by clicking on "Extended Metadata" in the main menu of the project:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/project-metadata.png)

- After saving a shortcut to the metadata as JSON-LD is available by clicking on the RDF icon: 

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/project-jsonld.png)

## Metadata for Datasets

- Metadata for a dataset can be added by right-clicking on the dataset and selecting "Extended Metadata":

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-rc.png)

- Multiple properties for describing the data are available: 

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-metadata.png)

- After saving the metadata can be accessed by a single-click on a dataset:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-metadata-view.png)

- Title and description of the metadata are getting automatically machine-translated. By changing the language of the platform the corresponding translations are displayed:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/dataset-metadata-trans.png)

## Metadata for Files
- Metadata for a file can be added by right-clicking on the file and selecting "Extended Metadata":

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-rc.png)

- Note: Some properties can be auto-completed. This is done with the help of the LinDa vocabulary management:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-linda.png)

- A detailed description of the file can be added:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-metadata.png)

- The resulting Linked Data looks for example like this:

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/file-turtle.png)

## Additional Information

- Some extended metadata are also added to the search index of the platform and can be accessed there: 
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/metadata-search.png)

- The SPARQL interface allows detailed queries, e.g. return the title of datasets in English:
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/sparql.png)

- The result of the example:
![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/metadata/sparql-result.png)

