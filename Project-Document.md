# Project Document

> The goal of the project document is to connect the work carried out through the duration of the project to the business needs. This document should explain how the built work items are interconnected and the nature of their connection.

> The project document needs to be maintained by the team and reviewed on a regular basis. If working in sprints, it is recommended to at least update the sprint goals list and connect to deliverables.

## Problem Statement

X has the following issues,

1. Information 1 is not ready...
2. Information 2 is inaccessible...
3. Does not know how to interpret Information 3...
4. ...

### Who is X?

X is responsible for gathering, understanding and communicating,

1. Concept 1 with a brief description...
2. Concept 2 with a brief description...
3. ...

X reports to Y. Y is responsible for,

1. Concept 3 with a brief description...
2. ...

X delegates to Z. Z is responsible for,

1. Concept 4 with a brief description...
2. ...

## Proposed Solution

Project will do the following to solve X's problem,

1. Feature 1 - explain how this feature will solve X's problem and which components are involved to achieve this feature
2. Feature 2 - explain how this feature will solve X's problem and which components are involved to achieve this feature
3. ...

### Deliverables

> Cost can be in time and money. Remember to separate development and maintenance costs for the planned lifespan of the project.

1. Deliverable 1 - what are the tangible assets and the individual cost of this deliverable
    1. Component 1 - with a description of this asset and cost of this component
    2. ...
2. Deliverable 2 - what are the tangible assets and the individual cost of this deliverable
    1. Component 3 - with a description of this asset and cost of this component
    2. ...
3. ...

### Duration

> The duration is never a strict deadline but is needed for making a plan, a budget and a team.

A start date and end date based on the current vision.

### Budget

> An estimate of the budget allocated for each deliverable. This is always a strict estimate and is useful for limiting scope.

| Name          |    Cost |
| ------------- | ------: |
| Deliverable 1 | 100,000 |
| Deliverable 2 |      20 |
| ...           |     ... |
| **Total**     |   **0** |

### Roadmap

| Name        | Date                        |
| ----------- | --------------------------- |
| Wireframe   | Nov 01, 2020 → Nov 17, 2020 |
| Prototype   | Nov 13, 2020 → Nov 30, 2020 |
| MVP         | Nov 25, 2020 → Dec 31, 2020 |
| v1.0        | Dec 28, 2020 → Jan 31, 2021 |
| v2.0        | Jan 26, 2021 → Mar 26, 2021 |
| ...         | ...                         |
| end-of-life | Nov 22, 2021 → Dec 23, 2021 |

### Team

1. Product
    1. A - responsible for building the right thing
2. Project
    1. B - responsible for building fast
3. Design
    1. C - responsible for building the thing right
    2. D - responsible for building the thing right
4. Data
    1. E - responsible for building the thing right
    2. F - responsible for building the thing right
    3. G - responsible for building the thing right
5. Code
    1. H - responsible for building the thing right
    2. I - responsible for building the thing right
    3. J - responsible for building the thing right

### Solution Architecture

The proposed solution has the following components,

-   Component 1

    Component 1 is used to manage the data related Concept 1 and Concept 3.

    Responsibilites include,

    1. Responsiblity 1 - will take care of updating data.
    2. ...

-   Component 2

    Component 2 is used to transform data from Concept 1 into Concept 4.

    Responsibilites include,

    1. Responsibility 3 - will provide ability to visualize Concept 1.
    2. ...

-   ...

    ...

### Component Diagram

![component_diagram.png](component_diagram.png)

1. Component 1 and Component 2 are linked by a shared responsibility.
2. Component 4 needs Component 2 to provide the right data.

### Concepts

-   Concept 1

    Concept 1 refers to the arrow of time. The arrow of time is defined by the second law of thermodynamics, which says that in an isolated system, entropy tends to increase with time.

    Within the context of this project, time has the following properties,

    1. Property 1 - what can be the values of this property?
    2. Property 2 - how is this property related to property 1? (in case of derived attribute)
    3. ...

-   Concept 2

    Concept 2 refers to the unit commonly known as timezone. In this project, the UTC standard is used for all timezones.

    A timezone has the following properties,

    1. Start Latitude
    2. Stop Latitude
    3. Start Longitude
    4. Stop Longitude
    5. Offset

    Concept 2 is wholly dependent on Concept 1. Define the relation between the concepts and list relevant consequences for the proposed solution.

-   ...

    ...

### Assumptions

-   Component 1
    1. Data for Concept 1 is updated only once a year.
    2. Identifiers of Concept 3 is defined by IFRC.
    3. ...
-   Component 2
    1. Information for Concept 4 needs to be updated only at 8 am every Monday.
    2. ...
-   Component 3
    1. Dashboard is supported only on Internet Explorer 4 and above.
    2. ...
-   ...

    ...

### Limitations

1. Component 1
    1. Does not work when offline.
    2. ...
2. Component 2
    1. If dataset size exceeds 10GB then output will not be ready by 8 am.
    2. ...
3. Feature 1
    1. Expects the following properties in the specified format,
        1. Property 1 - 3 characters of the alphabet according to ISO standard
        2. ...

### Risks

Links to documents which help answer the following questions,

-   Business - **are we building the right thing?** For example, results from a prototype test.
-   Social - **do we have the right team?** For example, a roster of component owners.
-   Tech - **will it work? will it scale?** For example, an architecture diagram with technical specs.
-   Cost - **do we have the time? budget?** For example, an excel sheet with dates and balances.

### Design

Application databases follow relational database architecture.

Geo-databases follow graph architecture.

Interfaces follow minimalist design overlayed on Ionic 5.

Node services follow NestJS framework.

### Features

> Only document brief dDetails can be managed in external tools such as GitHub or Azure DevOps.

1. Feature 1
    1. User Story 1
    2. User Story 2
    3. ...
2. Feature 2
    1. User Story 3
    2. User Story 4
    3. ...
3. ...
    1. ...

### Screens

1. Screen 1
2. Screen 2
3. ...

### User Journey / Flows

X's flow through every feature of every screen

Y's flow through every feature of every screen

Z's flow through every feature of every screen

### Infrastructure

1. A server and a database for Component 1.
    1. Server specifications
        - 16 GB RAM
        - 4 cores
        - 24x7 availability
    2. Database specifications
        - 20 GB Memory
        - 2 cores
        - 2 TB
        - Redundancy
        - Postgres version with GIS support
2. A database for Component 3
    1. ...

### Code

1. Readme
2. Changelog
3. Testing Framework
4. Commit Format
    1. Conventional Commits with the commit message prefixed with Azure DevOps item number.
5. Release Cycle
6. Style Guide
    1. Prettier for JavaScript - link to prettier config
    2. Black for Python

### Workflow

Product Insights → Problem Validation → Design Sprint → Product Roadmap → Agile Development → New Product

### Maintenance

1. Access to infrastructure
2. Troubleshooting documentation
3. Backup and Restore instructions
4. Support channels
5. Feedback channels

---

### References

1. ...

---

### Points to Review

1. What are we building?
2. How are we building it?
3. Short Term vs Long Term
4. Building the right thing (PO) vs Building the thing right (Dev + Design) vs Building fast (Scrum Master)
5. Time vs Scope
