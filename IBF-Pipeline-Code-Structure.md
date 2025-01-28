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


## Class Forecast (Transform)

For an impact-based forecasting pipelines, Transform can be changed into Forecast to match with IBF data pipeline purposes. Forecast should perform the follows: 

- checks if the extracted hazard indication data exceeds given thresholds  

- identifies probability, severity levels of the hazard 

- calculate extent of the hazard 

- calculate exposure and vulnerability of the hazard 

Similarly to Extract, Forecast class consists of multiple methods/functions to serve the data extracting, of which a main method encapsulate sub transformation processes forecast.compute_forecast(). Consider hazard event definition from Extract above for structuring the analysis in this step. 

Load class can also be initiated within this class to pull from or send data to IBF relevant storage location. Data class is also called to structure data model through transformation processes. 

Example: In the IBF river flood pipeline, Forecast checks if the extracted GloFAS river discharge per administrative area per GloFAS station exceeds its threshold, identify flood extent scenario and calculate exposure and vulnerability. The threshold(s), exposure and vulnerability data are stored in IBF database and IBF data storage that is pulled by Load to the pipeline for the calculation. 

## Class Load 

Load class is in charge of connecting a pipeline to various IBF database and data storages (supporting resources). It includes methods that can be call to execute downloading and uploading data during the process steps. Since IBF data pipelines share the same set of supporting resources, this class could be reused. 

This also includes connections with different API services including sends forecast data to IBF portal via IBF API service.  

Consider hazard event definition from Extract and Forecast above for structuring the upload in this step. A complete API call comprises a set of forecast data of one hazard event. There are various requirements of an upload to the IBF API service for every hazard event scenario (see Class Scenarios). Even no event scenario has some requirements. Read more about requirement for data uploading [API for pipelines · rodekruis/IBF-system Wiki](https://github.com/rodekruis/IBF-system/wiki/API-for-pipelines) and consult IBF SW developers for more details.
