# 📦 Courier Management System

A full-stack **Courier Management System** built using the **MERN Stack**.
The application provides separate functionalities for **Customers, Staff, and Admin**, making it easier to manage courier bookings, shipments, tracking, deliveries, and reports.

---

## 🚀 Features

### 👤 Customer

* Register and Login
* Book a Courier
* Get Tracking ID
* Track Shipment
* View Courier/Booking History
* Manage Profile

### 👨‍💼 Staff

* Secure Staff Login
* View Assigned Shipments
* Manage Deliveries
* Update Shipment Status

### 🛡️ Admin

* Secure Admin Login
* Admin Dashboard
* Manage Customers
* Manage Staff
* Manage Shipments
* View Reports & Statistics

---

## 🧩 Main Modules

* User Management
* Customer Management
* Courier Booking
* Shipment Management
* Courier Tracking
* Staff Management
* Admin Management
* Authentication & Authorization
* Dashboard & Reports
* PDF Generation

---

## 🛠️ Technologies Used

### Frontend

* React.js
* React Router DOM
* Axios
* Chart.js
* React ChartJS 2
* Recharts

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* bcryptjs
* CORS
* dotenv
* PDFKit

---

## 📂 Project Structure

```text
courier-management-system/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   ├── server.js
│   └── ...
│
├── README.md
└── .gitignore
```

---

## 🔐 Authentication & Security

The application uses:

* **JWT** for authentication and role-based authorization
* **bcryptjs** for password hashing
* Protected routes for Customer, Staff, and Admin
* Environment variables for sensitive configuration

> ⚠️ Never upload your `.env` file or database credentials to GitHub.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/courier-management-system.git
cd courier-management-system
```

---

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder:

```env
PORT=5000
MONGO_URI=YOUR_MONGODB_CONNECTION_STRING
JWT_SECRET=YOUR_JWT_SECRET
```

Start the backend server:

```bash
npm run dev
```

If `npm run dev` is not configured:

```bash
node server.js
```

---

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The frontend will run on the development server provided by React.

---

## 🔄 How the System Works

```text
                    ┌──────────────┐
                    │   Customer   │
                    └──────┬───────┘
                           │
                  Register / Login
                           │
                    Book Courier
                           │
                    Tracking ID
                           │
                    Track Shipment
                           │
                           ▼
                    ┌──────────────┐
                    │    Staff     │
                    └──────┬───────┘
                           │
                  View Assigned Jobs
                           │
                   Update Status
                           │
                           ▼
                    ┌──────────────┐
                    │    Admin     │
                    └──────┬───────┘
                           │
                 Manage Complete System
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Customers     Staff       Shipments
                           │
                           ▼
                    Reports & Dashboard
```

---

## 📄 PDF Generation

The system supports **PDF generation using PDFKit** for courier-related documents and information.

---

## 📊 Dashboard & Reports

The Admin Dashboard provides an overview of:

* Customers
* Staff
* Shipments
* Courier activity
* Delivery statistics
* System reports

---

## 🔮 Future Enhancements

The project can be extended with:

* 📧 Email Notifications
* 📱 SMS Notifications
* 📍 Live GPS Tracking
* 💳 Online Payment Gateway
* 📈 Advanced Analytics
* 🔔 Real-Time Shipment Notifications
* 📱 Mobile Application

---

## 🎯 Project Highlights

* Full-stack MERN application
* Role-based access for Customer, Staff & Admin
* JWT-based authentication
* Courier booking and tracking
* Shipment management
* Staff delivery management
* Admin dashboard
* Reports and statistics
* PDF generation
* REST API based backend
* MongoDB database integration

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

* MERN Stack Development
* React.js Frontend Development
* Node.js & Express.js
* REST API Development
* MongoDB & Mongoose
* Authentication & Authorization
* JWT and Password Security
* Role-Based Access Control
* Git & GitHub

---

## 👩‍💻 Author

**Rashmi Chauhan**

M.Sc. (CA & IT)

---

## ⭐ Support

If you find this project useful, please consider giving the repository a ⭐ on GitHub.
