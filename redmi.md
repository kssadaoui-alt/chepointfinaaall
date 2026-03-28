# 🛒 SwiftCart – Fullstack E-Commerce Web Application

SwiftCart is a responsive and modern e-commerce web application designed to provide a smooth online shopping experience. It features a clean UI, fast performance, and a scalable backend.

---

## 👥 Team

* Karima Saadaoui
* Kawther Laazar
* Sihem Bouchnak

---

## 🚀 Tech Stack

### 🔹 Frontend

* Next.js
* React
* TailwindCSS
* Axios
* Framer Motion

### 🔹 Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### 🔹 Dev Tools

* Nodemon
* Multer
* CORS
* bcrypt

---

## 📁 Project Structure

```
SwiftCart/
│
├── client/        # Frontend (Next.js)
├── server/        # Backend (Node.js + Express)
└── README.md
```

---

## 🧑‍💻 How to Run This Project Locally

### ✅ Prerequisites

Make sure you have installed:

* Node.js & npm
* MongoDB (local) or MongoDB Atlas

Check installation:

```bash
node -v
npm -v
```

---

## ⚙️ Installation Steps

### 🔹 Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/SwiftCart.git
cd SwiftCart
```

---

### 🔹 Step 2: Backend Setup

```bash
cd server

# Initialize project (if needed)
npm init -y

# Install dependencies
npm install express mongoose bcrypt cors multer nodemon
```

---

### 🔹 Step 3: Frontend Setup

```bash
cd ../client

# Initialize project (if needed)
npm init -y

# Install dependencies
npm install next react react-dom axios framer-motion react-icons react-router-dom react-toastify swiper

# Install dev dependencies
npm install -D tailwindcss @tailwindcss/postcss
```

---

## 🔐 Environment Variables

Create a `.env` file inside the `server` folder and add:

```
MONGO_URL=your_mongodb_connection_url
PORT=5000
```

---

## ▶️ Running the Project

### 🔹 Start Backend

```bash
cd server
npm start
```

---

### 🔹 Start Frontend

```bash
cd client
npm run dev
```

---

## 🌟 Features

* 🛍️ Product listing and details
* 🛒 Shopping cart system
* 🔐 User authentication
* 📦 Order management
* 📱 Responsive design

---

## 📌 Notes

* Make sure MongoDB is running before starting the backend
* Replace the MongoDB URL with your own connection string
* Ensure both frontend and backend are running simultaneously

---

## ❤️ Acknowledgment

This project was built as part of a learning journey in fullstack web development.

---
