NOT UP-TO-DATE! This page is only a very early draft of some definitions.

# DEFINITION OF IBF SYSTEM 
a system that displays and disseminates early warning notifications for an incoming disaster and visualizes relevant information to support decision making following the country early action protocol

# SYSTEM COMPONENTS & DEFINITIONS

- **IBF System** components:
* IBF dashboard (a.k.a. Portal)
* IBF API (backend, including alerts)
* IBF pipelines, i.e. implementations of the trigger models
* IBF database

- **IBF pipeline**
 1. ingest meteorological data
 2. forecast
   1. compute severity [0, 1] for lead time (to do: move from fixed lead time to continuous time)
   3. compute exposure, i.e. any data supporting severity (to do: list exposure layers)
 4. upload this information using IBF API
Note: the pipeline should upload all information regardless of severity, each times it runs.

- **alert**: the action of notifying the user about severity for lead time; managed by IBF API.

- **threshold**: criterion according to which severity classes are attributed.

to do: define severity class (country-specific, e.g. high-medium-low) for IBF System
to do: discuss the notion of "event" --> Blaise, Aki, Gulfaraz (Jacopo to do)
to do: visualize this in a flowchart (Jacopo to do)



