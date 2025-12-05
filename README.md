# **Doctor App**

A full-stack web application that enables patients to book appointments, make secure online payments, receive SMS confirmations, and download prescriptions. Includes an admin doctor dashboard for managing bookings and generating prescriptions.

---

## **Tech Stack**

### **Frontend**

* React (Vite)
* FullCalendar
* Axios
* React Query
* Slate Editor (for prescription creation)

### **Backend**

* Node.js, Express.js
* MongoDB + Mongoose
* Razorpay Payment Integration
* SMS API (MSG91 / Twilio)
* PDF Generation (pdf-lib or Puppeteer)

---

## 📅 **Core Features**

### **1. Appointment Scheduling**

* Real-time slot availability
* Overlap prevention
* Pending → confirmed flow
* Automatic cleanup of unpaid pending bookings
* Admin slot management

### **2. Payments**

* Razorpay Checkout
* Secure server-side signature validation
* Auto-update appointment to *confirmed*

### **3. SMS Notifications**

* Message sent after successful payment
* Supports MSG91 or Twilio

### **4. Prescription Module**

* Doctor can create prescriptions
* Auto-apply digital letterhead
* Saved to database as PDF
* Patients can view/download

---

## 🗄️ **Directory Structure (recommended)**

```
doctor-appointment-booking/
│
├── client/              # React + Vite frontend
│   ├── src/
│   ├── public/
│   └── ...
│
├── server/              # Node.js backend
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── utils/
│   │   └── config/
│   └── ...
│
├── docs/                # Requirement documents & ERD
│
└── README.md
```

---

## 🛠️ **Setup Instructions**

### **1. Clone Repository**

```
git clone https://github.com/<your-username>/<repo-name>.git
```

### **2. Install Dependencies**

#### Client

```
cd client
npm install
```

#### Server

```
cd server
npm install
```

---

## 📦 **Run Development Environment**

### Client

```
npm run dev
```

### Server

```
npm run dev
```

---

## 📄 **Project Deliverables**

* Appointment calendar
* Secure payment flow
* SMS confirmation system
* Prescription module
* Database architecture
* API documentation
* Functional prototype
