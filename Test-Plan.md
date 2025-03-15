# Bearcat Finance Application  
**Last updated: March 14, 2025**  

## Introduction  

### Purpose of the Document  
This document outlines the testing strategy for the Bearcat Finance application. Its goal is to validate the functionality, performance, usability, and real-time synchronization of core features. The plan ensures the application functions correctly under various scenarios, including edge cases, error handling, and high availability.  

### Summary of the goals of the Test Plan  
- Validate the functionality of core features, such as user authentication, financial data management, expense tracking, budget tracking, savings goal tracking, real-time updates, and data synchronization.  
- Ensure backend (Golang/Echo) and frontend (React Native) components perform as expected, handling valid and invalid inputs correctly.  
- Verify seamless integration of features while maintaining data integrity, security, and high availability.  
- Test real-time data updates and high availability mechanisms.  
- Validate sign-out functionality and user update processes.  

### Constraints  
- The testing primarily focuses on unit testing, integration testing, and real-time data validation.  
- The application uses React Native for the frontend and Golang with Echo for the backend.  
- Testing will emphasize functionality, security, and synchronization across multiple devices.  

## References  
- [Bearcat Finance Project Charter] (https://github.com/chathuryareddy2212/GDPFall2024-Group3/wiki/Project-Charter-(Iteration-1)) 
- [Functional Requirements Documentation] (https://github.com/chathuryareddy2212/GDPFall2024-Group3/wiki/Functional-Requirements-List-%E2%80%93-Final) 

## Features  

### To Be Tested  

| Feature Description    | List of Functional Requirements |
|------------------------|--------------------------------|
| **User Authentication**  | FR 1.1, 1.2, 2.1, 3.2  |
| User login, sign-up, password reset, MFA, sign-out | FR 1.1, 1.2, 2.1, 3.2  |
| **User Updates**  | FR 10.1  |
| Updating user information, security settings | FR 10.1  |
| **Budget Management**  | FR 4.1, 4.2, 4.3  |
| Budget creation, tracking, adjustments | FR 4.1, 4.2, 4.3  |
| **Expense Management**  | FR 5.1, 5.2, 5.3  |
| Logging, categorizing, editing/deleting expenses | FR 5.1, 5.2, 5.3  |
| **Savings Goals**  | FR 6.1, 6.2, 6.3  |
| Creating, tracking, and adjusting savings goals | FR 6.1, 6.2, 6.3  |
| **Financial Data Updates**  | FR 7.1, 7.2, 7.3  |
| Transaction fetching, retrieval, deletion, update | FR 7.1, 7.2, 7.3  |
| **Real-Time Sync**  | FR 8.1  |
| Syncing data across devices in real-time | FR 8.1  |
| **Reports**  | FR 9.1, 9.2, 9.3  |
| Monthly/Weekly/Yearly reports of spending/income | FR 9.1, 9.2, 9.3  |
| **High Availability**  | FR 11.1  |
| Ensuring application remains available and operational during failures | FR 11.1  |

### Not to Be Tested  

| Feature Description    | List of Functional Requirements | Rationale |
|------------------------|--------------------------------|-----------|
| UI/UX design  | N/A  | Not included in unit tests, requires visual validation.  |
| Performance/load testing  | N/A  | Not covered by unit tests, requires dedicated performance testing.  |

## Approach  

### Tools  

#### Backend Testing (Golang/Echo)  
- **Testify**: Unit testing framework for backend functionality.  
- **Ginkgo/Gomega**: BDD-style testing framework.  
- **MySQL**: For interaction with the MySQL database.  

#### Frontend Testing (React Native)  
- **Jest**: Unit testing framework for React Native components.  
- **React Native Testing Library**: For testing React Native components and user interactions.  

### Methods  

#### Unit Testing  
- Backend tests will be written using Testify and Ginkgo to test backend functions such as authentication, financial data updates, and user management.  
- Frontend tests will use Jest and React Native Testing Library to test React Native components in isolation.  

#### Integration Testing  
- Ensure that changes made to financial data reflect in reports, budgets, and savings goals.  
- Validate seamless transaction fetching and bank API integration.  

#### Mocking and Stubbing  
- Use **Testify mock** for mocking database calls or external services during backend testing.  

## Test Deliverables  

For each functional requirement, the following will be created:  

- **Test Cases**:  
  - **General cases**: Typical use cases to validate core functionality.  
  - **Error cases**: Handling invalid inputs or edge cases.  
  - **Edge cases**: Boundary conditions, e.g., maximum expense amount or large budget sizes.  
- **How It Will Be Tested**:  
  - Unit and integration tests using Testify, Ginkgo, Jest, and Selenium.  
- **Pass/Fail Criteria**:  
  - A unit test passes if the function/component returns the expected result for given inputs and edge cases.  

## Test Cases  

### Login Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 1.1 | System authenticates correct credentials | Unit | | |
| FR 1.1 | System authenticates correct credentials | UI (Selenium) | | |
| FR 1.2 | System rejects incorrect password | Unit | | |
| FR 1.2 | UI feedback when incorrect password entered | UI (Selenium) | | |
| FR 1.3 | Test User Login | Unit/UI | | |
| FR 1.4 | Test User Signup | Unit/UI | | |
| FR 1.5 | Test User Password Reset | Unit/UI | | |
| FR 1.6 | Test Multi-Factor Authentication (MFA) | Security | | |

### Budget Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 2.1 | Test Budget Creation | Unit/UI | | |
| FR 2.2 | Test Budget Tracking | Unit/UI | | |
| FR 10.2 | Test Add expense to budget | Unit/UI | | |

### Expense Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 2.3 | Test Expense Logging | Unit/UI | | |
| FR 2.4 | Test Expense Categorization | Unit/UI | | |

### Savings Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 3.1 | Test Savings Goal Creation | Unit/UI | | |
| FR 3.2 | Test Savings Progress Tracking | Unit/UI | | |
| FR 10.1 | Test Add expense to saving goal | Unit/UI | | |

### Reports Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 4.1 | Test Dashboard Reports | UI | | |
| FR 4.4 | Test Interactive Charts | UI | | |

### Integration Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 4.2 | Test Bank Transaction Fetching | Integration | | |
| FR 4.3 | Test Real-Time Data Sync | Integration | | |
| FR 5.1 | Test Bank API Integration | Integration | | |
| FR 5.2 | Test External API Access | Integration | | |

### Interface Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 6.1 | Test Budget Management Interface | UI | | |
| FR 6.2 | Test Savings Management Interface | UI | | |
| FR 6.3 | Test Expense Management Interface | UI | | |

### Performance Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 7.1 | Test High Availability & Data Updates | Performance | | |

### Security Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 8.1 | Test Data Encryption at Rest | Security | | |
| FR 8.2 | Test Data Encryption in Transit | Security | | |

### Database Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 9.1 | Test Financial Data Storage | Database | | |
| FR 9.2 | Test Financial Data Retrieval | Database | | |
| FR 9.3 | Test Financial Data Deletion | Database | | |

## Pass/Fail Criteria  

- **Unit Tests**: A test passes if it returns the expected output for valid inputs and handles errors gracefully.  
- **Integration Tests**: Data changes must reflect correctly across modules without inconsistencies.  

## Wiki URL  
Bearcat Finance Wiki – *To be updated based on documentation location.*  
