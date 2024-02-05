# Software Design Doc

**Status:** Draft

**Author:** Mangat Toor

**Reviewer(s):** Yang Su

## Context

To ensure Airbnb compliance with local rules and regulations, data scraping is necessary to verify if each listing meets the required standards.

## Scope

- Scraping only Vancouver listings
- Retrieving limited information, including location, registration number, and Airbnb ID

## Goals

The primary goal of this project is to gather comprehensive information on all Airbnb listings in Vancouver, including their associated registration numbers.

## Non-goals

- Data scraping beyond the Vancouver region.
- Collecting extensive information beyond the specified data points.

## Overview

![Airbnb Regulation Overview](https://github.com/OpenBCca/airbnb-regulation/assets/19850401/04b0236b-1e65-4865-b15b-796e0158939b)

## Detailed Design

### Scraper

- Utilizing Scrapy for data scraping from Airbnb (python)

### Data Cleaner

- Cleans data before being handled by the repository. Eg. dealing with undefined and wrong types etc.

### Repository

- Manages the writing of data to a persistent storage (a CSV file for now)

## Contracts

### Listing

- Stores data for the Airbnb listing, including Airbnb ID, registration ID, and location

## Alternative Design

[Provide alternative design considerations here]

## Testing Strategies

- **Scraper:**
  - Utilize Selenium to test data scraping from Airbnb
  - using scrapy's own testing utilities


- **Data Validator:**
  - Implement Jest for data validation testing
  - using scrapy's own testing utilities

- **Repository:**
  - Use Jest to test the persistence of data
  - using scrapy's own testing utilities



