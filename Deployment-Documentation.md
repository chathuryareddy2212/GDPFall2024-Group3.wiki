# Bearcat Finance - Deployment Guide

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

## Deployment Requirements

### 1. Infrastructure Requirements
- **Cloud Provider:** AWS
- **Compute Services:** EC2 (for backend)
- **Database:** MySQL (Amazon RDS)
- **Authentication:** JWT

### 2. Software Requirements
- **Backend:** Node.js with Express
- **Frontend:** React Native
- **Database Management:** MySQL (using MySQL Workbench for local setup)
- **Package Manager:** npm
- **Process Manager:** PM2
- **Environment Variables:** Managed via `.env` file

---

## Steps for Deployment

### 1. Create AWS Account and Setup Database

#### 1.1 Create an AWS Account
- Go to AWS and sign up for an account if you don't already have one.
- Provide billing information and select the free tier for cost-saving.

#### 1.2 Create a MySQL Database in Amazon RDS
- Go to the **RDS Dashboard** in the AWS Management Console.
- Select **Create Database** and choose **MySQL** as the database engine.
- Choose the **Free Tier** option if eligible.
- Configure your database with:
  - **DB instance identifier**
  - **Master username** and **password**
- During setup, create the following databases:
  - `bearcat_bank`
  - `bearcat_finance_app`
  - `bearcat_otp`
- Ensure the database is **publicly accessible** so your EC2 instance can connect to it.
- After the database is created, note down the **endpoint, username, and password**.

---

### 2. Create EC2 Instance and Connect

#### 2.1 Launch an EC2 Instance
- Go to the **EC2 Dashboard** in AWS.
- Click **Launch Instance** and select **Ubuntu AMI** (instead of Amazon Linux 2).
- Select **t2.micro** instance type (Free Tier eligible).
- Configure the instance and **create a new key pair** (download the `.pem` file).
- Set the **security group** to allow:
  - SSH (port 22)
  - HTTP (port 80)
- Launch the instance.

#### 2.2 SSH into EC2 Instance
- Once the instance is running, go to **Instances** in the **EC2 Dashboard**.
- Select your instance and click **Connect**.
- Follow the instructions to SSH into the instance using the key pair:
  ```sh
  ssh -i your-key.pem ubuntu@your-server-ip
  ```

---

### 3. Install Node.js, PM2, and Necessary Packages

#### 3.1 Install Node.js and npm
```sh
sudo apt update
sudo apt install -y nodejs npm
```

#### 3.2 Install PM2 Process Manager
```sh
sudo npm install -g pm2
```

#### 3.3 Clone the Repository
```sh
cd ~
git clone https://github.com/chathuryareddy2212/GDPFall2024-Group3.git
cd GDPFall2024-Group3
```

#### 3.4 Install Dependencies
Navigate to each backend directory and install dependencies:
```sh
cd code/BearcatFinance
npm install
cd ../BearcatBank
npm install
cd ../BearcatOtp
npm install
```

---

### 4. Configure Database Credentials on Server

#### 4.1 Update `.env` Files
Create and update `.env` files for each backend service:

**For BearcatFinance:**
```sh
cd code/BearcatFinance
nano .env
```
Add the following content:
```ini
DB_HOST=your-db-endpoint
DB_USER=your-db-username
DB_PASSWORD=your-db-password
```

**For BearcatBank:**
```sh
cd ../BearcatBank
nano .env
```
Add the following content:
```ini
DB_HOST=your-db-endpoint
DB_USER=your-db-username
DB_PASSWORD=your-db-password
```

**For BearcatOtp:**
```sh
cd ../BearcatOtp
nano .env
```
Add the following content:
```ini
DB_HOST=your-db-endpoint
DB_USER=your-db-username
DB_PASSWORD=your-db-password
```

#### 4.2 Push the Code to Git Repository
```sh
git add .
git commit -m "Updated backend with DB credentials"
git push origin main
```

---

### 5. Start the Backend with PM2

#### 5.1 Start the Services
Run the following commands to start backend services using PM2:
```sh
pm2 start server.js --name "bearcat-finance"
pm2 start server.js --name "bearcat-bank"
pm2 start server.js --name "bearcat-otp"
```

### 🎉 Deployment Complete!
After this step, your application will be deployed and ready to use!
