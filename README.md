# cupcake-shop-
A full-stack MERN Cupcake Shop application with user authentication, product browsing, cart management, and order processing. Built with React, Node.js, Express, and MongoDB Atlas.
# Cupcake Shop Application 🍰

A full-stack MERN Cupcake Shop application with user authentication, product browsing, cart management, and order processing. Built using **React.js, Node.js, Express.js, and MongoDB Atlas**.

## Features

* User registration and login authentication
* Browse cupcake products
* Add products to cart
* Update/remove items from cart
* Order processing functionality
* Responsive UI
* Backend API integration with MongoDB Atlas

## Tech Stack

### Frontend

* React.js
* CSS / Bootstrap (if used)
* Axios
* React Router

### Backend

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* JWT Authentication
* bcrypt.js

## Project Structure

```bash
cupcake-shop/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   └── package.json
│
└── README.md
```

## Installation & Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd cupcake-shop
```

## Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder and add:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

Run backend server:

```bash
npm start
```

or (if using nodemon):

```bash
npm run dev
```

## Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
```

Run frontend:

```bash
npm start
```

## How to Run the Project

1. Start backend server
2. Start frontend server
3. Open browser and visit:

```bash
http://localhost:3000
```

Backend runs on:

```bash
http://localhost:5000
```

## API Endpoints

### Auth

* POST `/api/register`
* POST `/api/login`

### Products

* GET `/api/products`

### Cart

* POST `/api/cart/add`
* GET `/api/cart`
* DELETE `/api/cart/:id`

### Orders

* POST `/api/orders`

## Future Enhancements

* Payment gateway integration
* Admin dashboard
* Product search/filter
* Order tracking

## Author

**Amulya G L**

Built as a full-stack MERN project to demonstrate frontend, backend, authentication, and database integration skills.
