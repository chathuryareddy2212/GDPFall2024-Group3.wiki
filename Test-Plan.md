<html>
<body>
<!--StartFragment--><html><head></head><body><h3>Test Plan for Bearcat Finance Application</h3>
<h4>Last updated: March 6, 2025</h4>
<hr>
<h3>Introduction</h3>
<p><strong>Purpose of the Document</strong>:<br>
This test plan document outlines the testing strategy and approach for Bearcat Finance. The primary goal is to validate the functionality, performance, and usability of the core features in the application, specifically focusing on unit testing. The test plan aims to ensure that the system functions as expected under different scenarios, including edge cases and error handling.</p>
<p><strong>Summary of the Goals of the Test Plan</strong>:</p>
<ul>
<li>Ensure the functionality of Bearcat Finance’s core features, such as user authentication, financial data management, budget tracking, and goal setting.</li>
<li>Validate that backend functions (Node.js/Express) and frontend components (React Native) operate correctly with valid inputs and handle invalid inputs gracefully.</li>
<li>Ensure smooth integration of features and that the application maintains data integrity, security, and performance at the unit level.</li>
</ul>
<p><strong>Constraints</strong>:</p>
<ul>
<li>The testing focuses on unit testing and does not include UI or integration testing.</li>
<li>The application is built using React Native for the frontend and Node.js/Express with MySQL for the backend.</li>
<li>Testing will be conducted on the core features, with an emphasis on functionality validation.</li>
</ul>
<hr>
<h3>References</h3>
<ul>
<li><strong><a href="https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#">Bearcat Finance Project Description</a></strong></li>
<li><strong><a href="https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#">Functional Requirements Documentation</a></strong></li>
</ul>
<hr>
<h3>Features</h3>
<h4>To be tested</h4>

Feature Description | List of Functional Requirements
-- | --
User Authentication | FR 1.1, 1.2, 2.1, 3.2
User login, sign-up, password reset, MFA | FR 1.1, 1.2, 2.1, 3.2
Budget Management | FR 4.1, 4.2, 4.3
Budget creation, tracking, adjustments | FR 4.1, 4.2, 4.3
Expense Management | FR 5.1, 5.2, 5.3
Logging, categorizing, editing/deleting expenses | FR 5.1, 5.2, 5.3
Savings Goals | FR 6.1, 6.2, 6.3
Creating, tracking, and adjusting savings goals | FR 6.1, 6.2, 6.3
Financial Data | FR 7.1, 7.2, 7.3
Transaction fetching, retrieval, deletion, update | FR 7.1, 7.2, 7.3
Real-Time Sync | FR 8.1
Syncing data across devices in real time | FR 8.1
Reports | FR 9.1, 9.2, 9.3
Monthly/Weekly/Yearly reports of spending/income | FR 9.1, 9.2, 9.3


<hr>
<h3>Pass/Fail Criteria</h3>
<ul>
<li><strong>Unit Tests</strong>: A unit test is considered passed if the function returns the expected output for valid inputs. For error cases, the system should behave as expected (e.g., return an error message or reject invalid input). Edge cases should pass without causing crashes or unexpected behavior.</li>
</ul>
<hr>
<h3>Wiki URL</h3>
<ul>
<li><strong><a href="https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#">Bearcat Finance Wiki</a></strong><br>
<em>To be updated based on your project's documentation location.</em></li>
</ul></body></html><!--EndFragment-->
</body>
</html>### Test Plan for Bearcat Finance Application

#### Last updated: March 6, 2025

---

### Introduction

**Purpose of the Document**:  
This test plan document outlines the testing strategy and approach for Bearcat Finance. The primary goal is to validate the functionality, performance, and usability of the core features in the application, specifically focusing on unit testing. The test plan aims to ensure that the system functions as expected under different scenarios, including edge cases and error handling.

**Summary of the Goals of the Test Plan**:  
- Ensure the functionality of Bearcat Finance’s core features, such as user authentication, financial data management, budget tracking, and goal setting.
- Validate that backend functions (Node.js/Express) and frontend components (React Native) operate correctly with valid inputs and handle invalid inputs gracefully.
- Ensure smooth integration of features and that the application maintains data integrity, security, and performance at the unit level.

**Constraints**:  
- The testing focuses on unit testing and does not include UI or integration testing.
- The application is built using React Native for the frontend and Node.js/Express with MySQL for the backend.
- Testing will be conducted on the core features, with an emphasis on functionality validation.

---

### References

- **[[Bearcat Finance Project Description](https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#)](https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#)**  
- **[[Functional Requirements Documentation](https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#)](https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#)**

---

### Features

#### To be tested

| Feature Description                               | List of Functional Requirements              |  
| ------------------------------------------------- | -------------------------------------------- |  
| **User Authentication**                          | FR 1.1, 1.2, 2.1, 3.2                        |  
| User login, sign-up, password reset, MFA          | FR 1.1, 1.2, 2.1, 3.2                        |  
| **Budget Management**                            | FR 4.1, 4.2, 4.3                            |  
| Budget creation, tracking, adjustments            | FR 4.1, 4.2, 4.3                            |  
| **Expense Management**                           | FR 5.1, 5.2, 5.3                            |  
| Logging, categorizing, editing/deleting expenses  | FR 5.1, 5.2, 5.3                            |  
| **Savings Goals**                                | FR 6.1, 6.2, 6.3                            |  
| Creating, tracking, and adjusting savings goals   | FR 6.1, 6.2, 6.3                            |  
| **Financial Data**                               | FR 7.1, 7.2, 7.3                            |  
| Transaction fetching, retrieval, deletion, update | FR 7.1, 7.2, 7.3                            |  
| **Real-Time Sync**                               | FR 8.1                                       |  
| Syncing data across devices in real time          | FR 8.1                                       |  
| **Reports**                                      | FR 9.1, 9.2, 9.3                            |  
| Monthly/Weekly/Yearly reports of spending/income  | FR 9.1, 9.2, 9.3                            |  

#### Not to be tested

| Feature Description                                    | List of Functional Requirements | Rationale                                                       |  
| ------------------------------------------------------ | ------------------------------- | -------------------------------------------------------------- |  
| **UI/UX design**                                       | N/A                             | Not the focus of unit tests, as it requires visual validation.   |  
| **Cross-platform compatibility**                       | N/A                             | Not part of this test plan, as unit testing focuses on functionality. |  
| **Performance/load testing**                           | N/A                             | Not covered in this plan; unit testing is focused on specific functionalities. |  

---

### Approach

#### Tools

- **Backend Testing (Node.js/Express)**:
  - **Jest**: Testing framework for unit tests.
  - **Sinon**: Mocking library for isolated testing.
  - **MySQL**: For interaction with the MySQL database to validate data storage, retrieval, and updates.
  
- **Frontend Testing (React Native)**:
  - **Jest**: Unit testing framework for React Native components.
  - **React Testing Library**: For testing React Native components and simulating user interaction.
  
#### Methods

- **Unit Testing**:  
   - For backend, Jest will validate individual backend functions (e.g., user authentication, financial data management).
   - For frontend, Jest and React Testing Library will test React Native components in isolation.
  
- **Mocking and Stubbing**:  
   - Use **Sinon** to mock functions or database calls during backend testing.
  
---

### Test Deliverables

For each functional requirement, the following deliverables will be created:

1. **Test Cases**:
   - Test cases will be documented for each feature and functional requirement. These will include:
     - **General cases**: Typical use cases to validate core functionality.
     - **Error cases**: Input or edge cases that may trigger error handling or validation logic.
     - **Edge cases**: Boundary scenarios that test the limits of input data (e.g., maximum expense amount, large budgets).
  
2. **How It Will Be Tested**:  
   - Unit tests will be executed using Jest for backend functions and React Testing Library for frontend components.
   - Each unit test will test a specific function or component in isolation, ensuring it behaves as expected for a variety of inputs.

3. **Pass/Fail Criteria**:  
   - **Unit Tests**: A unit test is considered passed if the function/component returns the expected result based on input and edge cases.

---

### Test Cases

#### **User Authentication**

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |  
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |  
| FR 1.1      | System authenticates correct credentials             | Unit      |                    |           |  
| FR 1.2      | System rejects incorrect password                    | Unit      |                    |           |  
| FR 1.2      | UI feedback on incorrect password                    | UI (Selenium) |              |           |  

#### **Budget Management**

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |  
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |  
| FR 4.1      | System creates budget                               | Unit      |                    |           |  
| FR 4.2      | System tracks budget changes                        | Unit      |                    |           |  
| FR 4.3      | System adjusts budget based on spending pattern      | Unit      |                    |           |  

#### **Expense Management**

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |  
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |  
| FR 5.1      | System logs valid expense                           | Unit      |                    |           |  
| FR 5.2      | System categorizes expense correctly                | Unit      |                    |           |  
| FR 5.3      | System deletes/edits expenses                       | Unit      |                    |           |  

#### **Savings Goals**

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |  
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |  
| FR 6.1      | System creates savings goals                        | Unit      |                    |           |  
| FR 6.2      | System tracks progress of savings goals             | Unit      |                    |           |  
| FR 6.3      | System adjusts savings goals                        | Unit      |                    |           |  

---

### Pass/Fail Criteria

- **Unit Tests**: A unit test is considered passed if the function returns the expected output for valid inputs. For error cases, the system should behave as expected (e.g., return an error message or reject invalid input). Edge cases should pass without causing crashes or unexpected behavior.

---

### Wiki URL

- **[[Bearcat Finance Wiki](https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#)](https://chatgpt.com/c/67ca20fc-7728-8013-90be-46e9da6d0e5e#)**  
   *To be updated based on your project's documentation location.*