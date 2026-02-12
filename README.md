# 🚗 Car Rental Booking Website – Full Stack MERN Application

A production-ready full-stack car rental booking platform developed using the **MERN stack (MongoDB, Express.js, React.js, Node.js)**. This application delivers a seamless user experience for browsing and booking vehicles, while providing administrators with robust tools for managing inventory, users, and reservations.

---

## 🔧 Technology Stack

* **Frontend:** React.js, Tailwind CSS
* **Backend:** Node.js, Express.js
* **Database:** MongoDB (Mongoose ODM)
* **Authentication:** JSON Web Tokens (JWT)
* **Image Management:** ImageKit
* **Deployment Ready:** Cloud-compatible architecture

---

## ✨ Features

### User Module

* Secure user registration and authentication (JWT)
* Browse and search vehicles with filtering options
* View detailed car information with images
* Online booking with pickup location and date selection
* Booking management (view and cancel)
* Real-time availability tracking
* Fully responsive user interface

### Admin Module

* Administrative dashboard with analytics
* Car inventory management (add, update, delete)
* Booking monitoring and control
* User role management
* Revenue and usage statistics
* Optimized image uploads using ImageKit

### System Features

* RESTful API architecture
* Role-based access control
* Input validation and structured error handling
* Secure password hashing
* Scalable cloud deployment support

---

## 🏗️ Project Structure

```
car-rental-booking/
├── client/        # React Frontend
├── server/        # Node.js Backend
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── server.js
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites

* Node.js (v14+)
* MongoDB (local or Atlas)
* ImageKit account
* npm or yarn

### Clone Repository

```bash
git clone <repository-url>
cd car-rental-booking
```

---

### Backend Setup

```bash
cd server
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/car-rental
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d
IMAGEKIT_PUBLIC_KEY=your_public_key
IMAGEKIT_PRIVATE_KEY=your_private_key
IMAGEKIT_URL_ENDPOINT=your_url_endpoint
NODE_ENV=development
```

Start backend:

```bash
npm run dev
```

---

### Frontend Setup

```bash
cd client
npm install
```

Create `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
```

Start frontend:

```bash
npm run dev
```

---

## 📚 API Overview

### Authentication

* `POST /auth/register`
* `POST /auth/login`
* `GET /auth/me`

### Cars

* `GET /cars`
* `GET /cars/:id`
* `POST /cars` (Admin)
* `PUT /cars/:id` (Admin)
* `DELETE /cars/:id` (Admin)

### Bookings

* `GET /bookings`
* `POST /bookings`
* `PUT /bookings/:id`
* `DELETE /bookings/:id`

### Admin

* `GET /admin/stats`
* `GET /admin/users`
* `GET /admin/bookings`

---

## 🔒 Security

* JWT-based authentication
* Bcrypt password encryption
* Protected API routes
* Role-based authorization
* Server-side validation
* Controlled CORS configuration

---

## 🗄️ Database Models

### User

```js
{ name, email, password, role, createdAt }
```

### Car

```js
{ brand, model, pricePerDay, availability, images, category, location }
```

### Booking

```js
{ user, car, pickupDate, returnDate, totalPrice, status }
```

---

## 🌐 Deployment

* **Frontend:** Vercel / Netlify
* **Backend:** Render / Railway / Heroku
* **Database:** MongoDB Atlas

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**R. Riyas Mohammed**
ICT EXPO Project – Full Stack MERN Application

---

## 🙏 Acknowledgments

MongoDB · Express.js · React.js · Node.js · Tailwind CSS · ImageKit · Axios · React Router
