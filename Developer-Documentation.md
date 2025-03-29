# Bearcat Finance Developer Setup Guide

---

## Group Information
**Group Topic:** Bearcat Finance - Personal Finance Management App  
**Group Number:** 3  
**Group Members:**  
- Chathurya Reddy Aenugu  
- Anil Kumar Meda  
- Kalyan Chakravarthy Jogula  
- Dinesh Bali  
- Sri Nihitha Mandadi  

---

## Tools and Services Used

### Backend
- **Node.js**: JavaScript runtime environment for backend.
- **Express.js**: Web framework for building the REST API.

### Frontend
- **React Native**: Framework for building the mobile app (iOS/Android).

### Version Control
- **Git**: For version control of the codebase.
- **GitHub**: Repository hosting platform.

### Database
- **MySQL**: For the local database setup.

---

## Setting Up the Development Environment

### 1. Install Prerequisites

#### 1.1 Node.js and npm
- Download and Install **Node.js**.
- **npm (Node Package Manager)** comes bundled with Node.js.

#### 1.2 Git
- Download and Install **Git**.

#### 1.3 MySQL
- Download and Install **MySQL**.

---

### 2. Clone the Repository
Clone the project repository from GitHub:
```sh
git clone https://github.com/chathuryareddy2212/GDPFall2024-Group3.git
cd GDPFall2024-Group3
```

---

### 3. Setup Backend

#### 3.1 Install Dependencies
Navigate to the backend directories and install the necessary packages:
```sh
# For BearcatFinance
cd code/BearcatFinance
npm install

# For BearcatBank
cd code/BearcatBank
npm install

# For BearcatOtp
cd code/BearcatOtp
npm install
```

#### 3.2 Configure Local Database Credentials

##### Create the Databases in MySQL
Open MySQL and create the following three databases:
```sql
CREATE DATABASE bearcat_finance;
CREATE DATABASE bearcat_bank;
CREATE DATABASE bearcat_otp;
```

##### Update `.env` Files with Local Database Credentials
After cloning the repository, navigate to the backend directories of **BearcatFinance, BearcatBank, and BearcatOtp**, and create/update the `.env` files with the following details:

**For BearcatFinance:**
```sh
cd code/BearcatFinance
nano .env
```
Add the following:
```ini
DB_HOST=localhost
DB_USER=your-db-username
DB_PASSWORD=your-db-password
DB_NAME=bearcat_finance
```

**For BearcatBank:**
```sh
cd ../BearcatBank
nano .env
```
Add the following:
```ini
DB_HOST=localhost
DB_USER=your-db-username
DB_PASSWORD=your-db-password
DB_NAME=bearcat_bank
```

**For BearcatOtp:**
```sh
cd ../BearcatOtp
nano .env
```
Add the following:
```ini
DB_HOST=localhost
DB_USER=your-db-username
DB_PASSWORD=your-db-password
DB_NAME=bearcat_otp
```

#### 3.3 Push the Code to Git Repository
```sh
git add .
git commit -m "Updated backend with local DB credentials"
git push origin main
```

#### 3.4 Start the Servers
After setting up the environment and installing dependencies, you need to start the backend servers:

**Start BearcatFinance Server:**
```sh
cd code/BearcatFinance
node index.js
```

**Start BearcatBank Server:**
```sh
cd ../BearcatBank
node index.js
```

**Start BearcatOtp Server:**
```sh
cd ../BearcatOtp
node index.js
```

---

### 4. Verify the Servers Are Running
After starting each server, verify that all servers are running by opening the following endpoints in your browser or using Postman:
- **BearcatFinance:** http://localhost:3000
- **BearcatBank:** http://localhost:3001
- **BearcatOtp:** http://localhost:3002

If the servers are running successfully, you should see the respective API responses.

---

### 5. Setup Frontend (React Native)

#### 5.1 Install Dependencies for Frontend
```sh
cd code/BearcatFrontend
npm install
```

#### 5.2 Start the Frontend Development Server
```sh
npm start
```
This will open the React Native development server, and you can test the mobile app on your local simulator (Android/iOS).

---

### 6. Running the Code for Testing

#### 6.1 Test Backend Locally with Jest

##### Install Dependencies for Backend Testing
```sh
npm install
```

##### Run the Backend Tests
```sh
npm test
```
This will execute the Jest test suite and test all backend functionality, including authentication, API routes, and business logic. The tests will interact with the backend API endpoints:
- **http://localhost:3000** (BearcatFinance)
- **http://localhost:3001** (BearcatBank)
- **http://localhost:3002** (BearcatOtp)

#### 6.2 Test Frontend Locally with Jest

##### Install Dependencies for Frontend Testing
```sh
npm install
```

##### Run the Frontend Tests
```sh
npm test
```
This will run the Jest test suite for React Native components.

---

## Conclusion
You have now successfully set up the Bearcat Finance development environment on your local machine. You can run both the backend and frontend, and test their functionalities using Jest.
