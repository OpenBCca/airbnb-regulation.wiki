# Airbnb Regulation

## 1. Project Title and Description

- **Title**: Airbnb Regulation
- **Description**: Illegal Airbnb listings are contributing to housing shortage in BC. This project aims to flag Airbnb listings that violates BC short-term rental policy.
## 2. Project Objectives

- Determine if Airbnb listing violates BC short-term rental policy
- Generate report on Airbnb listings that violates BC rental policy
- Generate report on a weekly cadence
- Store reports for future analysis

## 3. Project Scope
- **In Scope**:
    - Location: BC lower mainland
    - BC Short-term rental policy violation check
        1. Valid business registration number
    - Time range: now to the future
    - Report: Contains which policy is violated
- **Out of Scope**:
    - Time range: no reporting in the past
    - Sorting/Grouping of report

## 4. Budget Information
- Infrastructure: min: 0$-100$/month - can be done on local machines.
- Storage: min: 0$-10$/month - can be done on local machines

## 5. Project Timeline
- **Start Date**: `2024-01-20`
- **End Date**: `2024-04-20`
- **Milestones**:
    - Phase 1 MVP: 1 month
        1. Listing ingestion can obtain all of Airbnb Vancouver listings
        2. Listing ingestion can obtain listing location and registration number
        3. Policy evaluation engine created with a mock policy
        4. Listing can be store via mock repository
        5. Listings can be fetched via mock repository
        6. Report generated with fake data
    - Phase 2 MUP: 1 month
        1. Listing ingestion automated running with weekly cadence
        2. Policy evaluation engine can evaluate with Business Registration Number policy
        3. Listings stored via repo
        4. Listings fetched via repo
        5. Report generated with real data
        6. Report stored
        7. Infrastructure setup
    - Phase 3: 1 month
        1. Listing ingestion automated running with weekly cadence
        2. Ingestion listings in all of lower mainland
        3. Possible additional policies added or Business registration number policy refined
        4. Report generated with real data
        5. Report stored

## 6. Key Stakeholders
- Government of BC
- Sam (our dear concerned citizen)

## 7. Project Manager and Team
- **Project Lead**: Yang
- **Project Manager**: Tony
- **Team Members**:
    - Nam (Policy Evalution Module Lead)
    - Mangat (Injestion Module Lead)
    - Alja (Report Module Lead)

## 8. Resources Required
- compute: workers/cron jobs
- storage
- possible queueing system

## 9. Risk Management Plan
- Lack of money to run infrastructure
    - Mitigation: Run locally
- No access to business registration number
    - Mitigation: Find other policies that we can easily evaluate
- PII
    - Mitigation: Store only what is needed
- Unable to extract information from Airbnb listings
    - Mitigation: None, this project depends on this premise 