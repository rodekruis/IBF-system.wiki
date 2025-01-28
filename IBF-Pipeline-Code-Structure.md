These requirements is consistently modular, reusable, and can be adapted to various specific use case/ hazard type: 

1. **Processing workflow**: a pipeline should be built with explicit ETL (Extract, Transform, Load) workflow enable modularity between retrieving, processing and storing/sending data. In the IBF context, Transform is renamed to Forecast. 

2. **Structure design**: object-oriented programming should be adopted to structure a pipeline to organize structurally data and methods that manipulate that data. 

Combining both, each process should be a dedicated class that consists of necessary functions supporting that process. Visually, a generic data pipeline is depicted in Figure x. 

TODO: Add diagram

Directory structure is recommended as follows, particularly when using Poetry for app packaging. The main pipeline code locates in pipeline-name/pipeline-name and configuration is in config.yaml within the config directory. 

```
pipeline-name 
├── pyproject.toml 
├── README.md 
├── .env 
├── config 
│   └── config.yaml 
├── pipeline-name 
│   ├── __init__.py 
│   ├── data.py 
│   ├── extract.py 
│   ├── forecast.py 
│   ├── load.py 
│   ├── pipeline.py 
│   ├── scenarios.py 
│   ├── secrets.py 
│   └── settings.py 
├── tests 
│   └── __init__.py 
```

## Class Extract 

**Extract** performs extracting external raw data of hazard indicator(s) from one or multiple sources by geographical area of interest. 

This **Extract** class consists of multiple methods/functions to serve the data extracting. These methods/functions could vary depends on data type format of the hazard indicator(s). Not matters methods/functions embodied, a main method encapsulate sub extraction processes **extract.get_data()**. 

Note that hazard event should be clearly defined from the beginning as in this Extract step as well as following. See this document [API for pipelines · rodekruis/IBF-system Wiki](https://github.com/rodekruis/IBF-system/wiki/API-for-pipelines) for definitions of hazard event per hazard type. 

Load class can be initiated within this class to pull data (like administrative divisions) from or send extracted data to IBF relevant storage locations. Data class is also called to structure data model through extraction processes. 

Example: In the IBF river flood pipeline, **Extract** calculates GloFAS river discharge per administrative areas per GloFAS station. The administrative area data is stored in a database that is pulled by Load to the pipeline for the calculation.