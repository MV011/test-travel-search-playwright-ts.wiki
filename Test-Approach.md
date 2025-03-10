## 1. Overview
This document describes the entire testing plan for Google Travel Search application. 
This testing strategy was created through exploratory testing of the application for its functionality from a black box perspective. 
From these observations, test cases were created in the form of feature files in BDD style. 
The current testing effort includes core search, filters and sorting, travel modules integration, accommodation details, and the map functionalities.

## 2. Scope
- **Target Application:** [Google Travel Search](https://www.google.com/travel/search)
- **Testing Focus Areas:**
    - **Core Search Functionality:** Verifying search queries, handling invalid inputs, date selection, and guest modifications.
    - **Filters and Sorting:** Ensuring that filtering, sorting, and price range adjustments work correctly.
    - **Accommodation Details:** Reviewing accommodation details, pricing information, and reviews/ratings.
    - **Integration Across Travel Modules:** Confirming consistent data and smooth navigation between modules such as Flights, Hotels, Rentals, and Explore.
    - **Map Functionality:** Testing interaction with map markers to view accommodation details.

## 3. Goals
The initial goal was to extract a test suite to cover Smoke tests and some more complex or negative scenarios that would be run as part of Regression.
The scenarios are outlined below and are split into 5 categories, which I considered the most relevant to cover.
Unfortunately, due to time constraints and some difficulties, not all identified scenarios are automated at this point.


## 4. Scenarios Outlined

### 4.1 Core Search Functionality (search-core.feature)
- **8 automated scenarios completed, covering the following aspects:**
  - Returning relevant search results for valid queries.
    - Displaying search bar suggestions.
    - Handling invalid inputs and scenarios with no results.
    - Managing date selections through the date picker.
    - Modifying guest counts in the search criteria.

### 4.2 Filters and Sorting (filters.feature)
- **2 automated scenarios**
  - Filters smoke test scenario. Verify that when searching for hotels (e.g., "New York"), setting the sort order to "Lowest price" and adjusting the minimum price appropriately filters results.
  - A regression scenario that covers four combinations of data sets to more thoroughly test the filters **(the final assertion step for this scenario is incomplete at the moment)**

### 4.3 Integration Across Travel Modules (search-integration.feature)
- **1 automated scenario**
  - Navigating to the Flights and Explore pages to ensure that data like search location, guest count and dates are maintained across other components of the application
  - *Observation:* An issue was noted where guest counts (specifically, children converting to adults) may behave unexpectedly when navigationg to Explore or Flights.

### 4.4 Accommodation Details
- **Not automated**
  - Viewing Accommodation Details
  - Checking Pricing Information
  - Verifying Reviews and Ratings
  - Verifying galery and additional information

### 4.5 Map Functionality
- **Not automated**
  - Clicking map markers to open the Overview details pannel for an accomodation

## 5. Automation Project Outline
The project has the following structure
```
test-travel-search-playwright-ts/
├── src/
│   ├── enums/              # Type definitions for enumerated values
│   ├── features/           # BDD feature files (Gherkin syntax)
│   ├── fixtures/           # Custom test fixtures
│   ├── pages/              # Page Object Models
│   │   ├── components/     # Reusable UI components
│   ├── steps/              # Step definitions for BDD scenarios
│   ├── support/            # Helper utilities and configuration
│   └── types/              # TypeScript interface definitions
├── playwright.config.ts    # Playwright configuration
├── tsconfig.json           # TypeScript configuration
└── package.json            # Project dependencies and scripts
└── run-tag.js              # Script that allows for execution of specific Gerkin tags from the command line
```

### 5.1 Tech Stack
- Playwright
- Playwright-BDD
- Typescript

## 6. Execution and Reporting
- **Test Execution:**  
  Tests are currently intended to be run locally for the scope of this exercise.
- **Reporting:**
- A report is generated for each test run. Playwright traces are saved for each failure and can be used to debug failures.