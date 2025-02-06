This guide describes the process, reference software architecture and coding requirements for developing an IBF System Data Pipeline (IBF Pipeline).

The goal of this guide is to bring consistency throughout all IBF Pipelines, have an aligned on development process, and make sure that the Pipelines adhere to quality requirements like scalability, modularity, reusability and maintainability.

---

# Table of Contents
1. [Requirements](#requirements)
2. [Packaging](#packaging)
3. [[IBF Pipeline DTAP]]
4. [[IBF Pipeline Code Structure]]
5. [Resources](#resources)
6. [[API for pipelines]]

---

## Requirements
IBF Pipelines need to adhere to the following general requirements:
1. Main programming language should be Python
2. One data pipeline per hazard for all countries
3. No country, hazard or specific exception  in the pipeline code
4. All country-, hazard-specific settings should be in configuration file
5. Clear documentation and simple approach to add new country via the configuration file in a pipeline 

## Packaging
For IBF Pipeline packaging, adhere to the following:
1. Use packaging tool for dependency management such as [Poetry](https://python-poetry.org)
2. Dockerise the entire package for easy deployment

## Resources
These are resources to support the operations of a pipeline: data factory and data storage. They connect with the pipeline in different ways: 
#### Data factory
Data factory proceeds to download from sources raw unstructured hazard indication data and put to the storage account. 

#### Data storage
The pipeline interacts with these resources by calling relevant Load functions within the pipeline.
- Storage account stores raw unstructured hazard indication data (GloFAS raster, etc), flood extents, exposure and vulnerability (population, etc).
- CosmosDB stores intermediate and final forecast (transformed) data.