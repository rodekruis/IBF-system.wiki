These are resources to support the operations of a pipeline: data factory and data storage. They connect with the pipeline in different ways: 

## Data factory 

Data factory proceeds to download from sources raw unstructured hazard indication data and put to the storage account. 

## Data storage 

The pipeline interacts with these resources by calling relevant Load functions within the pipeline. 

- Storage account stores raw unstructured hazard indication data (GloFAS raster, etc), flood extents, exposure and vulnerability (population, etc). 

- CosmosDB stores intermediate and final forecast (transformed) data. 