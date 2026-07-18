# 🚚 Courier Management System

A full-stack Courier Management System developed using the MERN Stack. This application enables customers to book and track courier shipments, staff to manage deliveries, and administrators to monitor the complete courier management process through dedicated dashboards.

---

# ✨ Features

## 👤 Customer
- Customer Registration & Login
- Book New Courier
- Track Shipment using Tracking ID
- View Courier History
- Profile Management

## 👨‍💼 Staff
- Secure Staff Login
- View Assigned Shipments
- Update Shipment Status
- Delivery Management

## 👨‍💻 Admin
- Secure Admin Login
- Dashboard & Reports
- Manage Customers
- Manage Staff
- Manage Shipments
- System Statistics

---

# 🛠️ Technologies Used

## Frontend
- React.js
- React Router DOM
- Axios
- Chart.js
- React ChartJS 2
- Recharts
- React Leaflet
- Leaflet
- Google Maps API
- Lucide React

## Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs
- CORS
- dotenv
- PDFKit

---

# 📂 Project Structure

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

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/courier-management-system.git
```

---

## Backend Setup

```bash
cd backend
npm install
nodemon server.js
```

or

```bash
node server.js
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

# 🔐 Environment Variables

Create a `.env` file inside the `backend` folder.

Example:

```env
PORT=5000
MONGO_URI=Your_MongoDB_URL
JWT_SECRET=Your_JWT_Secret
```

> Do not upload the `.env` file to GitHub.

---

# 📊 Modules

- Customer Module
- Staff Module
- Admin Module
- Shipment Management
- Courier Tracking
- Authentication & Authorization
- Dashboard & Reports

---

# 📄 PDF Support

The system supports PDF generation using **PDFKit**.

---

# 📈 Future Enhancements

- Email Notifications
- SMS Notifications
- Live GPS Tracking
- Payment Gateway
- Delivery Analytics
- Mobile Application

---

# 👩‍💻 Author

**Rashmi Chauhan**

M.Sc. (CA & IT)

---

# ⭐ GitHub

If you like this project, please consider giving it a ⭐.