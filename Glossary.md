### Definition of IBF System 
a system that displays and disseminates early warning notifications for an incoming disaster and visualizes relevant information to support decision making, following the country early action protocol.


### System components & definitions

The components of the **IBF System** are
* **IBF portal**, consisting of
    * **IBF dashboard**, i.e. the frontend
    * **IBF API**, i.e. the backend
* **IBF pipelines**, i.e. implementations of trigger models
* **IBF database**


### Main Concepts

- **disaster type**: IBF has separate forecasts and dashboard tabs for each disaster type: *floods*, *flash floods*, *typhoon*, *drought*, *malaria*. Also referred to as *hazard type*.
- **event**: IBF pipeline can identify and upload 0 or more events in each pipeline run, where events can differ in terms of geographical location, *lead time*, *severity*, *exposure* and *probability*.
- **lead time**: Amount of time between forecast and forecasted start of *event*.
- **alert**: General term for either **warning** or **trigger**, meaning any event passing the lowest severity threshold set for that country and disaster type. Equivalent to **event**.
- **warning**: An *alert*/*event* that does not exceed *trigger* thresholds, but does exceed the (lowest) warning threshold (out of potentially multiple).
- **trigger**: An *alert*/*event* that exceeds the *trigger* threshold, which is typically set by *severity*, but alternatively by *lead time* or *accuracy*. A *trigger* can be forecasted by the pipeline, or it can be "set" by a user based on a forecasted warning.
- **notification**: An *alert* can or cannot lead to a notification, through either *email* or *WhatsApp*.
- **severity**: Measure of severity of a forecasted event. This measure directly relates to the different warning thresholds there might be. Is in principle separate from that event being a *trigger* or not.
- **exposure**: Measure of exposure of a forecasted event. There is a typically a **main exposure indicator** such as *population affected*, but any number of exposure indicators can be defined per country and disaster type. 
- **probability**: Measure of probability of a forecasted event. E.g. operationalized by percentage of ensemble runs exceeding a certain severity threshold in the pipeline.


#### **IBF pipelines**
the IBF pipelines roughly follow three steps:
1. **ingest** hazard and vulnerability data, from external data providers
2. **forecast** the risk and potential impact of hazards for given lead time(s)
    * compute _severity_, _probability_, and _exposure_
4. send this information to the IBF portal
Note: the pipelines upload all information, also if no _events_, each time they run.


