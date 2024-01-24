# Architecture for Report Module

Status: Draft

Author: Alja Cekada

Reviewer(s): Yang Su

## Goal
The primary objective is to generate report based on the fetched listings from the policy evaluation module.

## Overview
The Report Module is responsible for generating reports for each individual listing. It initiates this process by retrieving listing data from the listing store on a particular cadence via the listing repository, following the Listing Store Contract. The report generation service then sends the acquired data to the policy evaluation module based on the Policy Evaluation Contract. After receiving evaluated data, the report generation module generates reports as defined in the Report Generation Contract. These generated reports are stored in a dedicated storage via the report storage repository for potential analysis.

## Scope
- In Scope:
    - Generating report based on the listings recieved from policy evaluation module
- Out of Scope:
    - Sorting/Grouping of reports
    - UI for displaying reports

## Architecture Flow
1. Fetch data from the listing store.
2. Send fetched data to the policy evaluation module.
3. Receive evaluated data from the policy evaluation module.
4. Generate report for each listing.
5. Save generated reports.

## Architecture Diagram
![architecture diagram](https://gcdnb.pbrd.co/images/VtGHG6QuUVox.jpg?o=1)

## Architecture Details

### Contracts
Contracts are established between components to ensure seamless interaction. Key contracts include:

#### 1. **Listing Store Contract:**
Defines how data is fetched from the listing store.

Format: CSV

Expected data:
* Listing ID
* Listing address
* Registration number

#### 2. **Policy Evaluation Contract:**
Describes the data format sent to the policy evaluation module.

Format: *need to agree on*

Expected data:
* Listing ID
* Registration number
* Listing address

#### 3. **Report Generation Contract:**
Specifies the input and output of report generation.

Input format: *need to agree on*

Output format: HTML

Expected data:
* Listing ID
* Listing address
* Description of violation ('Violates policy X because of Y' or N/A if doesn't violate any policies)

*Decided not to include host details because of privacy concerns.*

### Listing Store
Listing Store is locally saved CSV file with listing data.

### Report Store and report format
Report Store is locally saved HTML file. Reports will follow a standardized format using the Jinja template engine. The format of the report includes a table containing information such as Listing ID, Listing Address, and violations for specific policies (Policy X, Policy Y, Policy Z). Each row in the table corresponds to a specific listing, providing a clear overview of policy compliance for each property. The values in the table indicate whether a listing violates a particular policy, with "Yes" indicating a violation, "No" indicating compliance, and "N/A" indicating that the policy is not applicable to the listing.

``` HTML
<body>
     <table>
        <tr>
            <th>Listing ID</th>
            <th>Listing Address</th>
            <th>Policy X Violation</th>
            <th>Policy Y Violation</th>
            <th>Policy Z Violation</th>
        </tr>
        <tr>
            <td>189356</td>
            <td>123 Main Street</td>
            <td>Yes</td>
            <td>No</td>
            <td>No</td>
        </tr>
        <tr>
            <td>345709</td>
            <td>456 Oak Avenue</td>
            <td>No</td>
            <td>N/A</td>
            <td>N/A</td>
        </tr>
    </table>
</body>
```

### Tools:
* Language: Python
* Report generation: Jinja
* Data store: files stored locally

## Testing Strategies
Testing is crucial to ensure the reliability and correctness of the Report Module. The following testing strategies will be employed:

1. Unit Testing:
* Check if listing repository is being created.
* Check if listing is being fetched from listing repo.
* Test if the evaluator is being called for each fetched listing.
* Check if the report file is being generated:

2. Integration Testing:
* Check if report generation service generates HTML report with expected data.