## Software Design Doc

Status: Draft

Author: Mangat Toor

Reviewer(s): Yang Su

### Context

In order to ensure Airbnb compliance with local rules and regulations, data scraping is necessary to verify if each listing meets the required standards.

### Scope

- Scrapping only Vancouver listing
- Getting only limited information like location, registration number and airBnb ID

### Goals

-The primary goal of this project is to gather comprehensive information on all Airbnb listings in Vancouver, including their associated registration numbers.

### Non-goals
- Data scraping beyond the Vancouver region.
- Collecting extensive information beyond the specified data points.

### Overview
![image](https://github.com/OpenBCca/airbnb-regulation/assets/19850401/04b0236b-1e65-4865-b15b-796e0158939b)


### Detailed Design
#### Scrapper
- Using Puppeteer || selenium to scrap data from airBnb (nodeJS)
#### Data Validator
- Validates data before being handled by repository
#### Repository
- Deals with writing date to some persistent storage(a csv file for now)

### Contracts
#### Listing
- Stores data for the airBnB listing. Currently will contain three value: airBnb ID, registration ID and location

### Alternative Design