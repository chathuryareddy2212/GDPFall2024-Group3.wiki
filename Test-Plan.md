# Test Plan for Bearcat Finance Application

## Last updated: March 6, 2025

---

### Introduction

**Purpose of the Document:**  
This document outlines the testing strategy for the Bearcat Finance application. Its goal is to validate the functionality, performance, and usability of the core features, specifically focusing on unit testing. This plan aims to ensure the application functions as expected under various scenarios, including edge cases and error handling.

**Goals of the Test Plan:**  
- Validate the functionality of core features, such as user authentication, financial data management, budget tracking, and goal setting.
- Ensure backend (Node.js/Express) and frontend (React Native) components perform as expected, handling valid and invalid inputs correctly.
- Ensure seamless integration of features, maintaining data integrity, security, and performance at the unit level.

**Constraints:**  
- The testing focuses on unit testing and does not cover UI or integration testing.
- The application uses React Native for the frontend and Node.js/Express with MySQL for the backend.
- Testing will be conducted on core features, emphasizing functionality.

---

### References

- **[Bearcat Finance Project Description](#)**  
- **[Functional Requirements Documentation](#)**  

---

### Features

#### To be tested

| Feature Description                                  | List of Functional Requirements    |  
| ---------------------------------------------------- | ---------------------------------- |  
| **User Authentication**                             | FR 1.1, 1.2, 2.1, 3.2             |  
| User login, sign-up, password reset, MFA             | FR 1.1, 1.2, 2.1, 3.2             |  
| **Budget Management**                               | FR 4.1, 4.2, 4.3                 |  
| Budget creation, tracking, adjustments               | FR 4.1, 4.2, 4.3                 |  
| **Expense Management**                              | FR 5.1, 5.2, 5.3                 |  
| Logging, categorizing, editing/deleting expenses     | FR 5.1, 5.2, 5.3                 |  
| **Savings Goals**                                   | FR 6.1, 6.2, 6.3                 |  
| Creating, tracking, and adjusting savings goals      | FR 6.1, 6.2, 6.3                 |  
| **Financial Data**                                  | FR 7.1, 7.2, 7.3                 |  
| Transaction fetching, retrieval, deletion, update    | FR 7.1, 7.2, 7.3                 |  
| **Real-Time Sync**                                  | FR 8.1                            |  
| Syncing data across devices in real time             | FR 8.1                            |  
| **Reports**                                         | FR 9.1, 9.2, 9.3                 |  
| Monthly/Weekly/Yearly reports of spending/income     | FR 9.1, 9.2, 9.3                 |  

#### Not to be tested

| Feature Description                                  | List of Functional Requirements  | Rationale                                             |  
| ---------------------------------------------------- | -------------------------------- | --------------------------------------------------- |  
| **UI/UX design**                                     | N/A                              | Not included in unit tests, requires visual validation. |  
| **Cross-platform compatibility**                     | N/A                              | Not within scope, unit testing focuses on functionality. |  
| **Performance/load testing**                         | N/A                              | Not covered by unit tests, performance testing is outside scope. |  

---

### Approach

#### Tools

- **Backend Testing (Node.js/Express):**
  - **Jest**: Unit testing framework for backend functionality.
  - **Sinon**: Mocking library to isolate backend tests.
  - **MySQL**: For interaction with the MySQL database.

- **Frontend Testing (React Native):**
  - **Jest**: Unit testing framework for React Native components.
  - **React Testing Library**: For testing React Native components and user interactions.

#### Methods

- **Unit Testing:**  
   - Backend tests will be written in Jest to test backend functions such as user authentication and financial data management.
   - Frontend tests will use Jest and React Testing Library to test React Native components in isolation.

- **Mocking and Stubbing:**  
   - Use **Sinon** for mocking database calls or external services during backend testing.

---

### Test Deliverables

For each functional requirement, the following will be created:

1. **Test Cases:**
   - **General cases**: Typical use cases to validate core functionality.
   - **Error cases**: Handling invalid inputs or edge cases.
   - **Edge cases**: Boundary conditions, e.g., maximum expense amount or large budget sizes.

2. **How It Will Be Tested:**  
   - Unit tests will be executed using Jest for backend functions and React Testing Library for frontend components.

3. **Pass/Fail Criteria:**  
   - A unit test passes if the function/component returns the expected result for given inputs and edge cases.

---
# Test Cases

## User Authentication

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 1.1      | System authenticates correct credentials         | Unit             |                    |           |
| FR 1.1      | System authenticates correct credentials         | UI (Selenium)    |                    |           |
| FR 1.2      | System rejects incorrect password                | Unit             |                    |           |
| FR 1.2      | UI feedback when credentials are incorrect       | UI (Selenium)    |                    |           |
| FR 2.1      | Test User Login                                  | Unit             |                    |           |
| FR 2.1      | Test User Login UI Feedback                      | UI (Selenium)    |                    |           |
| FR 3.2      | Test Multi-Factor Authentication (MFA)           | Unit             |                    |           |

---

## Budget Management

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 4.1      | System creates budget                            | Unit             |                    |           |
| FR 4.2      | System tracks budget changes                     | Unit             |                    |           |
| FR 4.3      | System adjusts budget based on spending pattern  | Unit             |                    |           |
| FR 4.3      | Test Budget Creation                             | UI (Selenium)    |                    |           |

---

## Expense Management

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 5.1      | System logs valid expense                        | Unit             |                    |           |
| FR 5.2      | System categorizes expense correctly             | Unit             |                    |           |
| FR 5.3      | System deletes/edits expenses                    | Unit             |                    |           |
| FR 5.1      | Test Expense Logging                             | UI (Selenium)    |                    |           |
| FR 5.2      | Test Expense Categorization                      | UI (Selenium)    |                    |           |

---

## Savings Goals

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 6.1      | System creates savings goals                     | Unit             |                    |           |
| FR 6.2      | System tracks progress of savings goals          | Unit             |                    |           |
| FR 6.3      | System adjusts savings goals                     | Unit             |                    |           |
| FR 6.1      | Test Savings Goal Creation                       | UI (Selenium)    |                    |           |
| FR 6.2      | Test Savings Progress Tracking                   | UI (Selenium)    |                    |           |

---

## Reports

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 9.1      | Test Dashboard Reports                           | Unit             |                    |           |
| FR 9.1      | Test Reports for Monthly/Weekly/Yearly Summary   | UI (Selenium)    |                    |           |

---

## Financial Data

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 7.1      | Test Bank Transaction Fetching                   | Unit             |                    |           |
| FR 7.2      | Test Financial Data Retrieval                     | Unit             |                    |           |
| FR 7.3      | Test Financial Data Deletion                     | Unit             |                    |           |
| FR 7.4      | Test Financial Data Updation                     | Unit             |                    |           |

---

## Real-Time Sync

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 8.1      | Test Real-Time Data Sync                         | Unit             |                    |           |

---

## Bank API Integration

| Requirement | Test Case Description                             | Test Type        | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | ---------------  | ------------------ | --------- |
| FR 7.1      | Test Bank API Integration                        | Unit             |                    |           |

---

### Pass/Fail Criteria

Unit Tests: A unit test is considered passed if the function returns the expected output for valid inputs. For error cases, the system should handle them gracefully (e.g., return error messages or reject invalid input). Edge cases should pass without crashes or unexpected behavior.

---

### Wiki URL

- **[Bearcat Finance Wiki](#)**  
   *To be updated based on your project’s documentation location.*
