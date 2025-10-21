
# User Authentication Website

This project is a full-stack web application that provides **user registration, login**, and a **homepage** using **React (TypeScript)** on the frontend and **Node.js + Express + Sequelize (MySQL)** on the backend.

---

## 🗂 Project Structure

```
user-auth-app/
├── client/               # React + TypeScript frontend
├── server/               # Node.js backend (Express + Sequelize)
└── README.md             # Project documentation
```

---

## ⚙️ Technologies Used

### Frontend (client)
- React + TypeScript (Vite)
- React Router DOM for routing
- Axios for API calls
- TailwindCSS for UI styling
- Zustand for state management

### Backend (server)
- Node.js + Express
- Sequelize ORM (with MySQL)
- JWT for authentication
- Bcrypt for password hashing
- Dotenv for environment variables
- CORS for cross-origin resource sharing

### Database
- MySQL

---

## 🚀 Getting Started

### Prerequisites
- Node.js >= 18
- MySQL >= 8.0

---

### 1️⃣ Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your `.env` file:
   ```env
   PORT=5000
   DB_HOST=localhost
   DB_USER=root
   DB_PASS=yourpassword
   DB_NAME=user_auth_db
   JWT_SECRET=your_secret_key
   ```

4. Run Sequelize migrations and seed (if applicable):
   ```bash
   npx sequelize db:create
   npx sequelize db:migrate
   ```

5. Start the server:
   ```bash
   npm run dev
   ```
   Server runs at: `http://localhost:5000`

---

### 2️⃣ Frontend Setup

1. Navigate to the frontend folder:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

4. Start the React development server:
   ```bash
   npm run dev
   ```
   Frontend runs at: `http://localhost:5173`

---

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and get JWT tokens
- `POST /api/auth/refresh-token` - Refresh JWT token
- `POST /api/auth/logout` - Logout and invalidate token

---

## 🧩 Folder Structure (Backend)

```
server/
├── config/
│   └── database.js        # Sequelize config
├── controllers/
│   └── auth.controller.js # Register/Login logic
├── models/
│   └── user.model.js      # User schema
├── routes/
│   └── auth.routes.js     # API routes
├── middleware/
│   └── auth.middleware.js # JWT verification
└── app.js                 # Express server entry
```

---

## 🧠 Database Schema

**users table:**
| Column | Type | Description |
|---------|------|-------------|
| id | INT (PK) | Auto increment |
| username | VARCHAR(100) | Unique username |
| email | VARCHAR(100) | User email |
| password | VARCHAR(255) | Hashed password |
| createdAt | DATETIME | Record creation |
| updatedAt | DATETIME | Record update |

---

## 🏠 Pages

### 1. Register Page
- Allows users to sign up with email, username, and password.

### 2. Login Page
- Authenticates users with JWT and redirects to Home.

### 3. Home Page
- Displays a welcome message and user information after login.

---

## 🧾 License
This project is for educational purposes only.
