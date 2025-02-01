# Bearcat Finance App - Meeting Minutes  
**Date:** 1/29/2025  
**Time:** 10:00 am  
**Location:** Classroom  

## Present Members  
- **Chathurya** - Project Manager  
- **Dinesh** - Developer  
- **Anil Kumar** - Product Owner  
- **Kalyan Chakravarthy** - Tester  
- **Sri Nihitha** - Business Analyst  
- **Mark Chai** – Client  

## Agenda  
- Discuss team responsibilities and progress on functional requirements.  
- Define iteration tasks, assign responsibilities, and prepare for the next client presentation.  

## Questions & Answers  

### User Login Implementation (Anil Kumar)  
**Question 1 (asked by Professor):** What authentication methods are we using for user login?  
**Answer (provided by Anil Kumar):** We are implementing email-password authentication with additional security features like account lockout after multiple failed attempts.  

**Question 2 (asked by Professor):** What challenges are expected in implementing user login?  
**Answer (provided by Anil Kumar):** The main challenges include securely storing user credentials, preventing brute-force attacks, and ensuring smooth user experience with proper validation and error handling.  

### Multi-Factor Authentication (Dinesh)  
**Question 3 (asked by Professor):** How are we handling MFA security concerns?  
**Answer (provided by Dinesh):** We are using time-based one-time passwords (TOTP) and integrating with an external MFA provider to enhance security. We are also implementing backup authentication methods for users who lose access.  

**Question 4 (asked by Professor):** What are the possible exceptions in MFA implementation, and how do we handle them?  
**Answer (provided by Dinesh):** Possible exceptions include expired OTPs, incorrect OTP entries, and server failures. We handle these by providing limited retry attempts, error messages, and alternative authentication options.  

### Bank API Transactions (Kalyan)  
**Question 5 (asked by Professor):** How do we validate responses from the Bank API?  
**Answer (provided by Kalyan):** We validate API responses by checking status codes, verifying data integrity, and ensuring compliance with expected response formats.  

**Question 6 (asked by Professor):** How do we handle API failures when fetching transactions?  
**Answer (provided by Kalyan):** We implement retry mechanisms, fallback options, and proper error logging to notify users about failures while ensuring data consistency.  

### Bank API Integration (Chathurya)  
**Question 7 (asked by Professor):** What are the best practices for integrating with a Bank API?  
**Answer (provided by Chathurya):** Best practices include using OAuth 2.0 for authentication, encrypting sensitive data, handling rate limits, and implementing secure API request headers.  

**Question 8 (asked by Professor):** How do we manage authentication tokens for API requests?  
**Answer (provided by Chathurya):** We securely store tokens using encrypted storage, refresh them when they expire, and follow token expiration policies to prevent unauthorized access.  

### Expense Table Attributes (Sri Nihitha)  
**Question 9 (asked by Professor):** What key attributes are included in the Expense table?  
**Answer (provided by Sri Nihitha):** The attributes include Expense ID, User ID, Category, Amount, Date, Payment Method, Recurring Status, and Notes.  

**Question 10 (asked by Professor):** How do we ensure consistency with the ER diagram?  
**Answer (provided by Sri Nihitha):** We cross-check the table structure with the ERD, enforce referential integrity with foreign keys, and validate data types to maintain consistency.  

## Action Items  
- **Action 1:** Anil Kumar to finalize and demonstrate the login functionality with unit tests.  
- **Action 2:** Dinesh to complete and validate MFA implementation with error handling.  
- **Action 3:** Kalyan to test and showcase transaction retrieval from the Bank API.  
- **Action 4:** Chathurya to complete the Bank API integration and validate authentication handling.  
- **Action 5:** Sri Nihitha to execute the Expense table migration script and verify table consistency.  

## Next Meeting  
**Date:** 2/14/2025  
**Time:** 10:00 am  
**Location:** Classroom  
