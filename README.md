# 🔥 Expenseless Backend — Expense Management API

This is the backend service for **Expenseless**, built using **Node.js, Express, MongoDB & JWT Authentication**.
It provides REST APIs for managing user accounts, expenses, incomes, categories and secure login functionality.

------------------------------------------------------------

## 🚀 Features

- User Signup & Login with JWT Authentication
- Add, Update & Delete Expenses
- Income Tracking APIs
- Account & Balance Handling
- Uses MongoDB with Mongoose Models
- Secure Routes using Middleware
- Fully ready to integrate with Frontend

------------------------------------------------------------

## 🛠 Tech Stack

- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- dotenv for env configs
- bcrypt for password hashing

------------------------------------------------------------

## 📁 Folder Structure (Markdown Bullet Format)

- **Expenseless-Backend/**
  - **models/** — Mongoose Schema Models
    - users.js
    - expenses.js
    - incomes.js
    - accounts.js
  - **middleware/** — Auth protection
    - fetchuser.js
  - db.js — MongoDB Connection
  - index.js — Main Server Entry Point
  - package.json
  - package-lock.json

------------------------------------------------------------

## ▶️ Run Locally

1. Clone Repository  
   git clone https://github.com/your-username/Expenseless-Backend.git  
   cd Expenseless-Backend

2. Install Dependencies  
   npm install

3. Add `.env` File  
   MONGO_URI=your_database_url  
   JWT_SECRET=your_secret_key  

4. Start Server  
   npm start

Backend runs on  
http://localhost:5000/

------------------------------------------------------------

## 🔥 Available API Endpoints

| Method | Endpoint            | Description                |
|--------|---------------------|----------------------------|
| POST   | /api/auth/create    | Register new user          |
| POST   | /api/auth/login     | Login + get auth token     |
| GET    | /api/expenses       | Fetch user expenses        |
| POST   | /api/expenses/add   | Add new expense            |
| PUT    | /api/expenses/update| Update expense             |
| DELETE | /api/expenses/delete| Delete expense             |

------------------------------------------------------------

### 🌐 Live Backend API

The backend is deployed and accessible at:

➡️ **https://expenseless-backend.onrender.com**

Use this URL as the base API endpoint when connecting from the frontend or Postman.

