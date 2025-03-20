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


| Feature Description | List of Functional Requirements |
|----------------------|--------------------------------|
| User Authentication | FR 1.1, 1.2, 1.3, 1.4, 1.5, 1.6 |
| User login, sign-up, password reset, MFA, sign-out | FR 1.1, 1.2, 1.3, 1.4, 1.5, 1.6 |
| User Updates | FR 10.1 |
| Updating user information, security settings | FR 10.1 |
| Budget Management | FR 2.1, 2.2, 10.2 |
| Budget creation, tracking, adjustments | FR 2.1, 2.2, 10.2 |
| Expense Management | FR 2.3, 2.4, 10.2 |
| Logging, categorizing, editing/deleting expenses | FR 2.3, 2.4, 10.2 |
| Savings Goals | FR 3.1, 3.2, 10.1 |
| Creating, tracking, and adjusting savings goals | FR 3.1, 3.2, 10.1 |
| Financial Data Updates | FR 9.1, 9.2, 9.3 |
| Transaction fetching, retrieval, deletion, update | FR 9.1, 9.2, 9.3 |
| Real-Time Sync | FR 4.3 |
| Syncing data across devices in real-time | FR 4.3 |
| Reports | FR 4.1, 4.4 |
| Monthly/Weekly/Yearly reports of spending/income | FR 4.1, 4.4 |
| High Availability | FR 7.1 |
| Ensuring application remains available and operational during failures | FR 7.1 |

## Not to Be Tested

| Feature Description | List of Functional Requirements | Rationale |
|----------------------|--------------------------------|-----------|
| UI/UX design | N/A | Not included in unit tests, requires visual validation. |
| Performance/load testing | N/A | Not covered by unit tests, requires dedicated performance testing. |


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


# Test Cases for Bearcat Finance App

## User Authentication

| Requirement | Test Case Description                        | Test Type | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-----------|--------------------|-----------|-------------------------|
| FR 1.1      | System authenticates correct credentials     | Unit      | Dinesh            | Yes       | 
[User Authentication.xlsx](https://github.com/user-attachments/files/19376269/User.Authentication.xlsx)
     
| FR 1.2      | System rejects incorrect password           | Unit      | Anil              | Yes       | 
[User Authentication.xlsx](https://github.com/user-attachments/files/19376273/User.Authentication.xlsx)
     |
| FR 2.1      | Test User Login UI Feedback                 | UI        | Dinesh            | Yes       | 
[User Authentication.xlsx](https://github.com/user-attachments/files/19376274/User.Authentication.xlsx)
    |
| FR 3.2      | Test Multi-Factor Authentication (MFA)      | Unit      | Chathurya         | Yes       | 
[User Authentication.xlsx](https://github.com/user-attachments/files/19376276/User.Authentication.xlsx)
    |
| FR 10.1     | Test User Update                            | Unit      | Kalyan            | Yes       | 
[User Authentication.xlsx](https://github.com/user-attachments/files/19376279/User.Authentication.xlsx)
     |
| FR 10.2     | Test User Signout                           | Unit      | Nihitha           | Yes       | 
[User Authentication.xlsx](https://github.com/user-attachments/files/19376280/User.Authentication.xlsx)
    |

---

## Budget Management

| Requirement | Test Case Description                        | Test Type | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-----------|--------------------|-----------|-------------------------|
| FR 4.1      | Test Create Budget                          | Unit      | Dinesh            | Yes       | 
[Budget Management.xlsx](https://github.com/user-attachments/files/19376284/Budget.Management.xlsx)
   |
| FR 4.2      | Test Fetch Budget                           | Unit      | Kalyan            | Yes       | 
[Budget Management.xlsx](https://github.com/user-attachments/files/19376288/Budget.Management.xlsx)
 |
| FR 4.3      | Test Update Budget                          | Unit      | Nihitha           | Yes       | 
[Budget Management.xlsx](https://github.com/user-attachments/files/19376289/Budget.Management.xlsx)
  |
| FR 4.4      | Test Delete Budget                          | Unit      | Anil              | Yes       | 
[Budget Management.xlsx](https://github.com/user-attachments/files/19376290/Budget.Management.xlsx)
  |

---

## Expense Management

| Requirement | Test Case Description                        | Test Type | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-----------|--------------------|-----------|-------------------------|
| FR 5.1      | Test Create Expense                         | Unit      | Chathurya         | Yes       | 
[Expense Management.xlsx](https://github.com/user-attachments/files/19376294/Expense.Management.xlsx)
|
| FR 5.2      | Test Fetch Expense                          | Unit      | Anil              | Yes       | 
[Expense Management.xlsx](https://github.com/user-attachments/files/19376297/Expense.Management.xlsx)
  |
| FR 5.3      | Test Update Expense                         | Unit      | Dinesh            | Yes       | 
[Expense Management.xlsx](https://github.com/user-attachments/files/19376298/Expense.Management.xlsx)
 |
| FR 5.4      | Test Delete Expense                         | Unit      | Kalyan            | Yes       | 
[Expense Management.xlsx](https://github.com/user-attachments/files/19376303/Expense.Management.xlsx)
  |

---

## Savings Goals

| Requirement | Test Case Description                        | Test Type | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-----------|--------------------|-----------|-------------------------|
| FR 6.1      | Test Create Savings Goal                    | Unit      | Kalyan            | Yes       | 
[Savings Goals.xlsx](https://github.com/user-attachments/files/19376307/Savings.Goals.xlsx)
 |
| FR 6.2      | Test Fetch Savings Goal                     | Unit      | Nihitha           | Yes       | 
[Savings Goals.xlsx](https://github.com/user-attachments/files/19376308/Savings.Goals.xlsx)
  |
| FR 6.3      | Test Update Savings Goal                    | Unit      | Anil              | Yes       | 
[Savings Goals.xlsx](https://github.com/user-attachments/files/19376311/Savings.Goals.xlsx)
 |
| FR 6.4      | Test Delete Savings Goal                    | Unit      | Dinesh            | Yes       | 
[Savings Goals.xlsx](https://github.com/user-attachments/files/19376315/Savings.Goals.xlsx)
 |

---

## Financial Data Updates

| Requirement | Test Case Description                        | Test Type | Person Responsible | Completed | Test Case Sheet                 |
|-------------|---------------------------------------------|-----------|--------------------|-----------|---------------------------------|
| FR 7.1      | Test Fetch Financial Data                   | Unit      | Dinesh            | Yes       | 
[Financial Data Updates.xlsx](https://github.com/user-attachments/files/19376319/Financial.Data.Updates.xlsx)
   |
| FR 7.2      | Test Update Financial Data                  | Unit      | Kalyan            | Yes       | 
[Financial Data Updates.xlsx](https://github.com/user-attachments/files/19376323/Financial.Data.Updates.xlsx)
  |
| FR 7.3      | Test Delete Financial Data                  | Unit      | Chathurya         | Yes       | 
[Financial Data Updates.xlsx](https://github.com/user-attachments/files/19376325/Financial.Data.Updates.xlsx)
   |

---

## Real-Time Sync

| Requirement | Test Case Description                        | Test Type   | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-------------|--------------------|-----------|-------------------------|
| FR 8.1      | Test Real-Time Sync Across Devices          | Integration | Dinesh            | Yes       | 
[Real-Time Sync.xlsx](https://github.com/user-attachments/files/19376329/Real-Time.Sync.xlsx)
     |

---

## Reports

| Requirement | Test Case Description                        | Test Type   | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-------------|--------------------|-----------|-------------------------|
| FR 9.1      | Test Monthly Report                         | Integration | Kalyan            | No        | 
[Reports.xlsx](https://github.com/user-attachments/files/19376341/Reports.xlsx)
 |
| FR 9.2      | Test Weekly Report                          | Integration | Nihitha           | No        | 
[Reports.xlsx](https://github.com/user-attachments/files/19376344/Reports.xlsx)
 |
| FR 9.3      | Test Yearly Report                          | Integration | Dinesh            | No        | 
[Reports.xlsx](https://github.com/user-attachments/files/19376346/Reports.xlsx)
  |

---

## High Availability

| Requirement | Test Case Description                        | Test Type   | Person Responsible | Completed | Test Case Sheet         |
|-------------|---------------------------------------------|-------------|--------------------|-----------|-------------------------|
| FR 11.1     | Test System Availability During Failures    | Integration | Chathurya         | No        | 
[High Availability.xlsx](https://github.com/user-attachments/files/19376347/High.Availability.xlsx)
      |

