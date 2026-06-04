# 🛍️ EcommercePro - Full Stack E-Commerce Platform

![Node.js](https://img.shields.io/badge/Node.js-v18.x-brightgreen)
![React](https://img.shields.io/badge/React-19.1.0-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-8.15.1-green)
![Express](https://img.shields.io/badge/Express-5.1.0-gray)
![License](https://img.shields.io/badge/License-ISC-lightgrey)

A modern, full-stack e-commerce application built with React and Node.js that demonstrates professional software engineering practices and contemporary web development patterns. This project showcases secure authentication, role-based access control, and a responsive user interface designed for optimal shopping experiences.

---

## 🎯 Project Overview

**EcommercePro** is a complete e-commerce solution that connects customers with a diverse product catalog while providing administrators with powerful management tools. The application solves the challenge of creating a scalable, secure marketplace platform with real-time inventory management and user-friendly shopping capabilities.

**Target Users:**
- **Customers:** Browse, search, and purchase products with a seamless checkout experience
- **Administrators:** Manage product inventory, inventory control, and monitor user accounts
- **Developers:** Learn best practices in full-stack development, authentication, and modern web architecture

---

## ✨ Standout Features

1. **Secure User Authentication & Authorization**
   - JWT-based token authentication with secure password hashing using bcrypt
   - Role-based access control (Admin vs. User roles)
   - Protected API endpoints with middleware verification

2. **Advanced Product Management**
   - Full CRUD operations for product inventory
   - Admin-exclusive features for product creation, updates, and deletion
   - Detailed product information and categorization

3. **Shopping Basket System**
   - Real-time shopping cart management
   - Add, remove, and modify product quantities
   - Persistent basket state using Redux Toolkit

4. **Responsive React Frontend**
   - Modern UI built with React 19 and Material-UI components
   - Redux Toolkit for predictable state management
   - Smooth client-side routing with React Router

5. **RESTful API Architecture**
   - Clean, well-structured Express API endpoints
   - CORS support for cross-origin requests
   - Comprehensive error handling and validation

6. **Database-Driven Architecture**
   - MongoDB integration with Mongoose ODM
   - Optimized schema design for relationships and queries
   - Persistent data storage with scalability

7. **Professional Code Organization**
   - Separation of concerns with controllers, models, and routes
   - Middleware pattern for cross-cutting concerns
   - Clear project structure for maintainability

---

## 🛠️ Technology Stack

### Frontend
- **React** (19.1.0) - Modern UI library with hooks and functional components
- **Redux Toolkit** (2.8.2) - State management with simplified redux patterns
- **React Router DOM** (7.6.2) - Client-side routing and navigation
- **Material-UI (MUI)** (7.1.2) - Professional UI component library
- **PrimeReact** (10.9.6) - Advanced React component suite
- **Styled Components** (6.1.19) - CSS-in-JS styling solutions
- **Emotion** (11.14.0) - CSS-in-JS library for dynamic styling
- **JWT Decode** (4.0.0) - JWT token parsing and validation

### Backend
- **Node.js** - JavaScript runtime environment
- **Express.js** (5.1.0) - Lightweight web application framework
- **MongoDB** (8.15.1) - NoSQL database for flexible data storage
- **Mongoose** - MongoDB object modeling and validation
- **Bcrypt** (6.0.0) - Password hashing and security
- **JWT** (9.0.2) - JSON Web Token authentication
- **CORS** (2.8.5) - Cross-Origin Resource Sharing middleware
- **Dotenv** (16.5.0) - Environment variable management

### Development Tools
- **Nodemon** (3.1.10) - Automatic server restart during development
- **React Scripts** (5.0.1) - Build and test utilities

---

## 📁 Project Structure

```
Final Project NodeReact/
├── client/                          # React Frontend Application
│   ├── public/
│   │   └── index.html              # Main HTML entry point
│   ├── src/
│   │   ├── App.jsx                 # Main React component
│   │   ├── App.css                 # Global styles
│   │   ├── index.jsx               # React app initialization
│   │   ├── app/
│   │   │   ├── store.jsx           # Redux store configuration
│   │   │   └── apiSlice.jsx        # Centralized API calls setup
│   │   ├── components/
│   │   │   ├── Home.jsx            # Home page component
│   │   │   ├── Nav.jsx             # Navigation component
│   │   │   ├── NavStyle.css        # Navigation styles
│   │   │   └── layout.jsx          # Layout wrapper component
│   │   ├── features/
│   │   │   ├── auth/               # Authentication feature module
│   │   │   │   ├── login.jsx       # Login page
│   │   │   │   ├── register.jsx    # Registration page
│   │   │   │   ├── authSlice.jsx   # Auth state management
│   │   │   │   ├── authApiSlice.jsx# API calls for auth
│   │   │   │   └── auth.css        # Auth component styles
│   │   │   ├── products/           # Product feature module
│   │   │   │   ├── Product.jsx     # Product listing component
│   │   │   │   ├── ProductAdmin.jsx# Admin product management
│   │   │   │   ├── SingleProduct.jsx # Product detail page
│   │   │   │   ├── productsApiSlice.jsx # Product API calls
│   │   │   │   ├── Product.css     # Product styles
│   │   │   │   └── SingleProduct.css # Single product styles
│   │   │   └── basket/             # Shopping basket feature
│   │   │       ├── Basket.jsx      # Basket display component
│   │   │       └── BasketApiSlice.jsx # Basket API integration
│   │   └── package.json            # Frontend dependencies
│   └── README.md
│
├── server/                          # Node.js/Express Backend
│   ├── config/
│   │   ├── corsOptions.js          # CORS configuration
│   │   └── dbConn.js               # MongoDB connection setup
│   ├── controllers/
│   │   ├── userController.js       # User login/register logic
│   │   ├── productController.js    # Product CRUD operations
│   │   └── basketController.js     # Basket management logic
│   ├── middleware/
│   │   ├── verifyJWT.js            # JWT token verification
│   │   └── verifyAdmin.js          # Admin role verification
│   ├── models/
│   │   ├── Users.js                # User data schema
│   │   ├── Product.js              # Product data schema
│   │   └── Basket.js               # Basket data schema
│   ├── Routes/
│   │   ├── userRoute.js            # User authentication routes
│   │   ├── productRoute.js         # Product management routes
│   │   └── basketRouter.js         # Basket operation routes
│   ├── public/                     # Static files directory
│   ├── server.js                   # Express server entry point
│   └── package.json                # Backend dependencies
│
└── README.md                        # Project documentation
```

---

## 🚀 Installation & Setup

### Prerequisites
- **Node.js** (v18.0 or higher)
- **npm** (v10.0 or higher)
- **MongoDB** (local installation or MongoDB Atlas cloud)
- **Git** (for version control)

### Backend Setup

1. **Navigate to server directory:**
   ```bash
   cd server
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment configuration:**
   Create a `.env` file in the server directory:
   ```env
   PORT=8900
   MONGODB_URI=mongodb://localhost:27017/ecommerce
   JWT_SECRET=your_jwt_secret_key_here
   JWT_EXPIRE=7d
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```
   The server will run on `http://localhost:8900`

### Frontend Setup

1. **Navigate to client directory:**
   ```bash
   cd client
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment configuration:**
   Create a `.env` file in the client directory:
   ```env
   REACT_APP_API_URL=http://localhost:8900/api
   ```

4. **Start the development server:**
   ```bash
   npm start
   ```
   The application will open at `http://localhost:3000`

---

## 📖 Usage Guide

### User Authentication

**Register a New Account:**
1. Click "Register" on the navigation bar
2. Enter username, password, email, and full name
3. Submit the form
4. Automatically redirected to login

**Login to Account:**
1. Click "Login" on the navigation bar
2. Enter your credentials
3. JWT token is stored in local storage
4. Redirected to homepage with authenticated access

### Shopping Experience

**Browse Products:**
1. Navigate to the Products page
2. View all available products with images and pricing
3. Click on any product for detailed information

**Add to Shopping Basket:**
1. Select a product or view product details
2. Choose quantity and click "Add to Basket"
3. View updated basket count in navigation

**Manage Basket:**
1. Click the basket icon in navigation
2. Review items, quantities, and total price
3. Adjust quantities or remove items as needed

### Admin Features

**Manage Products (Admin Only):**
1. Login with admin account
2. Access Admin Dashboard
3. Create new products with details and pricing
4. Update existing product information
5. Delete products from inventory

---

## 💾 Database/Data Models

### User Model
```javascript
{
  _id: ObjectId,
  userName: String (unique, required),
  password: String (hashed, required),
  fullName: String (required),
  email: String (required),
  phone: String (optional),
  role: String (enum: ["Admin", "User"], default: "User"),
  active: Boolean (default: true),
  createdAt: Date,
  updatedAt: Date
}
```

### Product Model
```javascript
{
  _id: ObjectId,
  name: String (required),
  description: String,
  price: Number (required),
  category: String,
  image: String (URL),
  stock: Number (required),
  rating: Number (0-5),
  createdBy: ObjectId (User reference),
  createdAt: Date,
  updatedAt: Date
}
```

### Basket Model
```javascript
{
  _id: ObjectId,
  userId: ObjectId (User reference),
  items: [{
    productId: ObjectId (Product reference),
    quantity: Number,
    price: Number,
    addedAt: Date
  }],
  totalPrice: Number,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🔌 API Endpoints

### User Routes
```
POST   /api/user/register        - Register new user
POST   /api/user/login           - Login and receive JWT token
```

### Product Routes
```
GET    /api/product              - Get all products
GET    /api/product/:id          - Get product by ID
POST   /api/product              - Create new product (Admin only)
PUT    /api/product              - Update product (Admin only)
DELETE /api/product/:id          - Delete product (Admin only)
```

### Basket Routes
```
GET    /api/basket               - Get user's basket
POST   /api/basket               - Add item to basket
PUT    /api/basket               - Update basket item quantity
DELETE /api/basket/:itemId       - Remove item from basket
```

### Example API Requests

**Register User:**
```http
POST /api/user/register
Content-Type: application/json

{
  "userName": "john_doe",
  "password": "securePassword123",
  "fullName": "John Doe",
  "email": "john@example.com"
}
```

**Login:**
```http
POST /api/user/login
Content-Type: application/json

{
  "userName": "john_doe",
  "password": "securePassword123"
}

Response:
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": { ... }
}
```

**Get All Products:**
```http
GET /api/product
```

---

## 🎓 What I Learned & Achievements

### Full-Stack Architecture
- Designed and implemented a complete MERN (MongoDB, Express, React, Node.js) stack application
- Understood separation of concerns and clean code architecture

### Security Implementation
- Implemented JWT-based authentication for secure user sessions
- Used bcrypt for password hashing to protect user data
- Created middleware for role-based access control (RBAC)
- Learned about CORS and secure cross-origin communication

### State Management
- Mastered Redux Toolkit for predictable state management
- Implemented API slice pattern for efficient data fetching
- Managed authentication state globally across the application

### Database Design
- Designed MongoDB schemas with proper relationships and references
- Optimized query patterns for performance
- Implemented data validation at both model and controller levels

### React Development
- Built functional components with modern React hooks
- Implemented client-side routing with React Router
- Created reusable component architecture
- Integrated UI libraries (Material-UI, PrimeReact) for professional appearance

### Backend Development
- Created RESTful API endpoints following best practices
- Implemented proper error handling and validation
- Structured code with controllers, models, and routes separation
- Used middleware for cross-cutting concerns

### Challenges Overcome
- **Complex State Management:** Solved cart state persistence across sessions
- **Authentication Flow:** Implemented secure JWT token management
- **Role-Based Authorization:** Created flexible permission system for admin features
- **CORS Issues:** Configured proper cross-origin policies

---

## ✅ Code Quality & Best Practices

### Testing Strategy
- Frontend: Unit tests for components using React Testing Library
- Backend: API endpoint testing with integration tests
- Run tests: `npm test` in respective directories

### Code Organization
- **MVC Pattern:** Controllers handle business logic, models define data structure, routes manage endpoints
- **Component Modularity:** Each feature is self-contained and reusable
- **Middleware Pattern:** Cross-cutting concerns handled via middleware functions

### Security Considerations
- Passwords hashed with bcrypt (10 salt rounds)
- JWT tokens with expiration (7-day default)
- Environment variables for sensitive configuration
- Input validation on both client and server
- Protected routes with authentication middleware

### Performance Optimizations
- Redux Toolkit reduces boilerplate and improves performance
- Lazy loading for React components
- Optimized API calls with Redux API Slice
- CSS-in-JS for dynamic styling without runtime overhead

---

## 🚀 Future Enhancements

1. **Advanced Product Features**
   - Product search and filtering
   - Product reviews and ratings system
   - Image upload functionality for admins

2. **Payment Integration**
   - Stripe or PayPal integration for real transactions
   - Order tracking and history
   - Invoice generation

3. **Enhanced User Features**
   - User profile management
   - Wishlist functionality
   - Order history and tracking

4. **Admin Dashboard**
   - Analytics and sales reporting
   - Inventory management visualization
   - User activity monitoring
   - Sales trends and statistics

5. **Performance & Scalability**
   - Implement caching strategies (Redis)
   - Database indexing optimization
   - Pagination for large product lists
   - Lazy loading images

6. **Additional Features**
   - Email notifications for orders
   - Chat support system
   - Product recommendations
   - Discount and coupon system

---

## 📦 Deployment & Production

### Backend Deployment (Heroku/Railway/Render)

1. **Prepare for production:**
   ```bash
   npm install --production
   ```

2. **Set environment variables:**
   - `MONGODB_URI` - Production MongoDB connection string
   - `JWT_SECRET` - Secure JWT secret key
   - `PORT` - Production port (default: 8900)

3. **Deploy:**
   - Push code to Git repository
   - Connect repository to deployment platform
   - Deploy triggers automatically on push

### Frontend Deployment (Vercel/Netlify)

1. **Build for production:**
   ```bash
   npm run build
   ```

2. **Deploy:**
   - Connect repository to Vercel/Netlify
   - Configure build command: `npm run build`
   - Configure public directory: `build`
   - Set environment variables for API URL

### Database Setup
- Use MongoDB Atlas for cloud hosting
- Configure IP whitelist for security
- Set up automated backups

---

## 🤝 Contributing Guidelines

Contributions are welcome! Please follow these guidelines:

1. **Fork the repository** and create a new branch
2. **Follow code style:** Use consistent naming conventions and formatting
3. **Write meaningful commits:** Clear commit messages describing changes
4. **Test your changes:** Ensure all tests pass before submitting
5. **Submit a pull request:** Include description of changes and improvements

### Code Standards
- Use ES6+ syntax consistently
- Follow REST API naming conventions
- Document complex functions with comments
- Keep functions small and focused (Single Responsibility Principle)

---

## 📄 License & Credits

**License:** ISC

**Libraries & Resources:**
- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [MongoDB Documentation](https://docs.mongodb.com)
- [Material-UI Component Library](https://mui.com)
- [PrimeReact Components](https://primereact.org)
- [JWT Best Practices](https://tools.ietf.org/html/rfc7519)
- [OWASP Security Guidelines](https://owasp.org)

---

## 📞 Contact & Support

For questions, issues, or suggestions:
- Open an issue on the repository
- Review the code documentation
- Check existing issues for solutions

---

**Created with ❤️ as a professional portfolio project showcasing modern full-stack web development practices.**

Last Updated: June 2026
