# 📚 Library Management System

A full-stack **Library Management System** built using **Node.js, Express.js, MySQL, HTML, CSS, Bootstrap, and JavaScript**. This application simplifies library operations by providing secure authentication, book management, user management, and book issue/return functionalities through an easy-to-use web interface.

---

## 🚀 Features

### 🔐 Authentication
- User Registration
- User Login
- JWT Authentication
- Password Encryption using bcrypt
- Role-Based User Management (Admin, Staff, Student)

### 📚 Book Management
- Add New Books
- Edit Book Details
- Delete Books
- View All Books
- Search Books
- Track Available Copies

### 👨‍💼 Admin Module
- Dashboard
- Manage Books
- Manage Users
- Issue Books
- Return Books
- View Library Statistics

### 👨‍🏫 Staff Module
- View Books
- Issue Books
- Return Books
- Search Books

### 👨‍🎓 Student Module *(In Progress)*
- Register & Login
- Search Books
- View Issued Books
- Return Books
- Update Profile

---

## 🛠 Tech Stack

### Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript (ES6)
- Fetch API

### Backend
- Node.js
- Express.js

### Database
- MySQL
- mysql2

### Authentication
- JSON Web Token (JWT)
- bcrypt.js
- dotenv

---

## 📂 Project Structure

```
Library-Management-System
│
├── config
│   └── db.js
│
├── controllers
│   ├── authController.js
│   ├── bookController.js
│   ├── issueController.js
│   └── userController.js
│
├── middleware
│   └── auth.js
│
├── models
│   ├── User.js
│   ├── Book.js
│   ├── Issue.js
│   └── Return.js
│
├── routes
│   ├── authRoutes.js
│   ├── bookRoutes.js
│   ├── issueRoutes.js
│   └── userRoutes.js
│
├── database
│   └── schema.sql
│
├── public
│   ├── css
│   ├── js
│   ├── images
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── books.html
│   ├── issue.html
│   └── return.html
│
├── .env
├── package.json
├── server.js
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/khushi-gupta05/Library-Management-System
```

### 2️⃣ Open Project

```bash
cd library-management-system
```

### 3️⃣ Install Dependencies

```bash
npm install
```

### 4️⃣ Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=library_management

JWT_SECRET=your_secret_key
```

### 5️⃣ Create Database

Import the SQL file

```
database/schema.sql
```

using MySQL Workbench.

### 6️⃣ Start the Server

```bash
npm start
```

or

```bash
node server.js
```

For development

```bash
npm run dev
```
## 🔐 User Roles

### 👨‍💼 Admin

- Manage Books
- Add/Edit/Delete Books
- Manage Users
- Issue Books
- Return Books
- View Dashboard Statistics

### 👨‍🏫 Staff

- Search Books
- Issue Books
- Return Books

### 👨‍🎓 Student

- Search Books
- View Issued Books
- Return Books
- Update Profile

---

## 📊 Database

Main Tables

- users
- books
- issues
- returns

---

## 🔄 Workflow

```
User

↓

Register / Login

↓

JWT Authentication

↓

Role Verification

↓

Dashboard

↓

Books

↓

Issue / Return

↓

Database
```

---

## 🎯 Future Enhancements

- Role-Based Dashboard
- Fine Management
- QR Code Based Book Issue
- Barcode Scanner Integration
- Email Notifications
- AI Book Recommendation
- PDF Report Generation
- Book Reservation System
- Responsive Mobile Design

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

---

## 👩‍💻 Author

**Khushi Gupta**

Final Year B.Tech Student

---

## ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub!
