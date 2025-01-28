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
