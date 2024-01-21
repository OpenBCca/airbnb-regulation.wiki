# Architecture for Report Module

Status: Draft

Author: Alja Cekada

Reviewer(s): Yang Su

## Context
The Report Module aims to provide a comprehensive system for generating and storing reports based on data fetched from a listing store. The primary objective is to handle both mock and real data, which is validated by evaluation module, and produce reports on particular cadence for each listing for further analysis.

## Scope
* Which policy is being violated
* Location of the listing

## Goals
1. Fetch data from the listing store.
2. Send fetched data to the policy evaluation module.
3. Receive data from the policy evaluation module.
4. Generate report for each listing.
5. Save generated reports.

## Non-goals
* Sorting/Grouping of reports
* UI for displaying reports

## Overview
The Report Module is responsible for generating reports for each individual listing. It initiates this process by retrieving listing data from the listing store via the listing repository. The module responsible for fetching new listings checks if there are new listings in the listing store on a particular cadence and forwards the acquired data to the policy evaluation module for assessment. The module responsible for pulling evaluated data, via the evaluated data repository, sends the evaluated data to the report generation module, which generates the report. In the event of a policy violation, the specific policy being violated is documented with the listing location. These generated reports are stored in a dedicated storage via the report storage repository for potential analysis.

![architecture diagram](https://gcdnb.pbrd.co/images/l3vkISvg4FMA.jpg?o=1)

## Detailed Design

### Tools:

* language: python
* backend: fastapi (high performance, asynchronous programming, automatic data validation, enforces RESTful API design)
* database: postgresql (support for complex queries, indexing, and analytics functions)
* data storage: csv (used for simple flat data)
* report generation: jinja


### Report Format
Reports will be generated in HTML and will follow a standardized format using the Jinja template engine. The report format will include:
- Listing Details: Information about the listing, fetched from the listing store.
- Policy Violations: Clearly indicating whether the listing violates any policies and, if so, specifying the violated policies.
- Additional Details: Any other relevant details or insights obtained during the policy evaluation.

## Contracts
Contracts are established between components to ensure seamless interaction. Key contracts include:
1. Listing Store Interaction Contract: Defines how data is fetched from the listing store, including the format and expected response.
2. Policy Evaluation Contract: Describes the data format sent to the policy evaluation module and the expected format of the response.
3. Report Generation Contract: Specifies the input data required for report generation and the format of the generated HTML reports.

## Testing Strategies
Testing is crucial to ensure the reliability and correctness of the Report Module. The following testing strategies will be employed:

1. Unit Testing: Individual components, such as data fetchers and report generators, will undergo unit testing to verify their functionality in isolation.
2. Integration Testing: Testing the interactions between components to ensure seamless data flow and proper integration.
3. End-to-End Testing: Comprehensive testing of the entire system, including fetching data, policy evaluation, report generation, and local saving.