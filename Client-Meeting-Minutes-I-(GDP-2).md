# Bearcat Finance App - Meeting Minutes  

**Date:** 1/24/2025  
**Time:** 10:30 am  
**Location:** Classroom  

---

## Present Members  
- **Chathurya** - Project Manager  
- **Dinesh** - Developer  
- **Anil Kumar** - Product Owner  
- **Kalyan Chakravarthy** - Tester  
- **Sri Nihitha** - Business Analyst  
- **Mark Chai** - Client  

---

## Agenda  
1. Review backend-only task progress.  
2. Discuss technical challenges and implementation details.  
3. Address professor's questions regarding technologies used.  

---

## Questions & Answers  

### **Anil Kumar - Database Migration Script for Users Table**  
**Question (asked by Professor):**  
*"What database management system did you use, and why?"*  
**Answer (provided by Anil Kumar):**  
"I used MySQL because it provides robust relational database management features, is well-suited for handling structured data, and aligns with our app's ERD design and requirements."  

---

### **Dinesh - Password Hashing and Secure Storage**  
**Question (asked by Professor):**  
*"What programming language and frameworks are you using for implementing password hashing?"*  
**Answer (provided by Dinesh):**  
"I used JavaScript along with Node.js and Express.js for the backend. For password hashing, I used the `bcrypt` library, which integrates seamlessly with our chosen stack."  

---

### **Kalyan Chakravarthy - Backend Service for User Creation**  
**Question (asked by Professor):**  
*"What programming language and backend framework did you use to implement user creation functionality?"*  
**Answer (provided by Kalyan Chakravarthy):**  
"I used JavaScript with Node.js and Express.js for the backend service. These technologies allowed us to implement validation logic."  

---

### **Chathurya - API Endpoint for Retrieving User Details**  
**Question (asked by Professor):**  
*"How did you ensure the API endpoint is functional and secure?"*  
**Answer (provided by Chathurya):**  
"I implemented token-based authentication for secure access and tested the endpoint with Postman to verify its functionality and error handling."  

---

### **Sri Nihitha - Logic for Duplicate User Check**  
**Question (asked by Professor):**  
*"How did you implement the logic to check for duplicate users?"*  
**Answer (provided by Sri Nihitha):**  
"I added a database query to check if an email already exists before inserting a new user, ensuring no duplicate records are created."  

---

## Action Items  
- **[Anil Kumar]:** Finalize and document the database migration script.  
- **[Dinesh]:** Share test results for password hashing implementation.  
- **[Kalyan Chakravarthy]:** Conduct integration tests for user creation functionality.  
- **[Chathurya]:** Refine API endpoint error handling and update documentation.  
- **[Sri Nihitha]:** Optimize duplicate user check logic for case-insensitivity.  

---

## Next Meeting  
**Date:** 2/7/2025  
**Time:** 10:30 am  
**Location:** Classroom  
