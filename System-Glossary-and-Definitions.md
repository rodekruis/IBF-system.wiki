NOT UP-TO-DATE! This page is only a very early draft of some definitions.

### DEFINITION OF IBF SYSTEM 
a system that displays and disseminates early warning notifications for an incoming disaster and visualizes relevant information to support decision making following the country early action protocol

### SYSTEM COMPONENTS & DEFINITIONS

The components of the **IBF System** are
* **IBF dashboard**, a.k.a. Portal, i.e. the frontend
* **IBF API**, i.e. the backend
* **IBF pipelines**, i.e. implementations of the trigger models
* **IBF database**

#### **IBF pipelines**
the IBF pipelines roughly follow three steps:
 1. **ingest** hazard and vulnerability data, from external data providers
 2. **forecast** the risk and potential impact of hazards for given lead time(s)
   1. compute _severity_, _likelihood_, and _risk_
   3. compute _exposure_, i.e. any data supporting severity
 4. upload this information using the IBF API
Note: the pipelines upload all information regardless of risk, each time they run.

#### **severity**
A continuous number ∈ [0, 1] representing the potential impact of a certain hazard.

#### **likelihood**
A continuous number ∈ [0, 1] representing the probability of a certain hazard to occur.

#### **risk**
A linear combination of severity and likelihood.

#### **risk level**
A discrete classification of risk, e.g. _high_, _medium_ and _low_ risk.

#### **threshold**
A criterion according to which risk classes are attributed.

#### **alert**
The action of notifying the user about risk and/or risk class.

#### **to do list**
- list and rationalize exposure layers
- move from fixed lead time to continuous time
- define risk class (country-specific, e.g. high-medium-low) for IBF System
- discuss the notion of "event" --> Blaise, Aki, Gulfaraz (Jacopo to do)
- visualize this in a flowchart (Jacopo to do)



