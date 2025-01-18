# Iteration Plan: Bearcat Finance App - Backend Tasks for Users Table
## New Tasks for Current Iteration (Backend-Only)

| Student      | Task                                                                                          | Verification                                                                                       |
|--------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Anil Kumar       | Create and execute a database migration script for the **Users** table.                       | Demonstrate the updated schema matches the ERD and verify table creation with sample queries.     |
| Dinesh        | Implement password hashing and secure storage for user passwords in the **Users** table.      | Unit tests demonstrating passwords are hashed and not stored in plaintext.                        |
| Kalyan     | Develop a backend service to create new users with validations (e.g., email format, password).| Integration tests showing successful user creation with valid data and rejection of invalid data. |
| Chaturiya       | Create an API endpoint for retrieving user details (e.g., name, email) by **UserID**.         | Demonstrate the API endpoint works with test cases via tools like Postman or automated tests.     |
| Sri Nihitha        | Add logic to check whether a user exists (by email) before creating a new user.               | Unit and integration tests verifying duplicate users cannot be created.                           |

---

## Plan for Verification of Completion
- **Daily Check-Ins:** Each member will report progress and blockers during daily standups.
- **Peer Code Reviews:** All backend tasks will be reviewed by at least one other team member before merging.
- **Task Demonstrations:** At the end of the week, each member will demo their completed backend functionality using a local or test environment.