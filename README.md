# donorHub - Blood Donation Management System

A comprehensive blood donation management system built with Node.js/Express backend and React frontend. This platform connects blood donors with recipients, manages donation requests, and facilitates the blood donation process.

## 🩸 Features

- **User Management**: Registration and authentication for donors and recipients
- **Blood Request System**: Create and manage blood donation requests
- **Donor Matching**: Find compatible donors based on blood type and location
- **Admin Dashboard**: Comprehensive admin panel for system management
- **Email Notifications**: Nodemailer integration for email communications

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.x or higher)
- **npm** or **yarn**
- **MongoDB** (v4.x or higher)
- A code editor (VS Code recommended)

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd donorHub
```

### 2. Backend Setup

Navigate to the backend directory and install dependencies:

```bash
# Install backend dependencies
npm install
```

#### Environment Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/donorHub
# OR for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/donorHub

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d

# Email Configuration (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# SSL Commerce (Payment Gateway)
STORE_ID=your_store_id
STORE_PASSWORD=your_store_password
IS_LIVE=false

# CORS
CLIENT_URL=http://localhost:5173

# Rate Limiting
RATE_LIMIT_WINDOW=15
RATE_LIMIT_MAX=100
```

#### Start the Backend Server

```bash
# Development mode with nodemon
npm start

# Production mode
npm run prod
```

The backend server will run on `http://localhost:5000`

### 3. Frontend Setup

Navigate to the frontend directory and install dependencies:

```bash
cd front
npm install
```

#### Environment Configuration

Create a `.env` file in the `front` directory:

```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

#### Start the Frontend Development Server

```bash
npm run dev
```

The frontend will run on `http://localhost:5173`

## 👤 Default Admin Credentials

Access the admin panel at: `http://localhost:5173/admin`

```
Email: suhag@gmail.com
Password: 123456
```

**⚠️ Important**: Change these credentials immediately after first login in production!

## 📦 Project Structure

```
donorHub/
├── backend/
│   ├── controllers/      # Request handlers
│   ├── models/          # MongoDB models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   ├── utils/           # Utility functions
│   ├── config/          # Configuration files
│   ├── index.js         # Entry point
│   └── package.json
│
└── front/
    ├── src/
    │   ├── components/  # React components
    │   ├── pages/       # Page components
    │   ├── services/    # API services
    │   ├── utils/       # Utility functions
    │   ├── assets/      # Static assets
    │   └── App.jsx      # Main App component
    ├── public/
    └── package.json
```

## 🔧 Available Scripts

### Backend

```bash
npm start          # Start development server with nodemon
npm run prod       # Start production server with PM2
npm test           # Run tests
```

### Frontend

```bash
npm run dev        # Start development server
npm run build      # Build for production
npm run preview    # Preview production build
npm run lint       # Run ESLint
```

## 🛠️ Technology Stack

### Backend

- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **Nodemailer** - Email service
- **Helmet** - Security headers
- **Express Rate Limit** - Rate limiting
- **Multer** - File uploads

### Frontend

- **React** (v19) - UI framework
- **Vite** - Build tool
- **React Router** - Routing
- **Axios** - HTTP client
- **Socket.io Client** - Real-time updates
- **Lucide React** - Icons
- **React Toastify** - Notifications
- **SweetAlert2** - Beautiful alerts

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- MongoDB sanitization to prevent NoSQL injection
- XSS protection with xss-clean
- HTTP Parameter Pollution (HPP) protection
- Security headers with Helmet
- Rate limiting to prevent abuse
- CORS configuration

## 📝 API Documentation

### Authentication Endpoints

```
POST /api/auth/register    - Register new user
POST /api/auth/login       - User login
GET  /api/auth/me          - Get current user
PUT  /api/auth/password    - Update password
```

### User Endpoints

```
GET    /api/users          - Get all users (Admin)
GET    /api/users/:id      - Get user by ID
PUT    /api/users/:id      - Update user
DELETE /api/users/:id      - Delete user (Admin)
```

### Blood Request Endpoints

```
GET    /api/requests       - Get all requests
POST   /api/requests       - Create new request
GET    /api/requests/:id   - Get request by ID
PUT    /api/requests/:id   - Update request
DELETE /api/requests/:id   - Delete request
```

## 🐛 Troubleshooting

### MongoDB Connection Issues

- Ensure MongoDB is running: `sudo systemctl status mongod`
- Check connection string in `.env`
- Verify network access if using MongoDB Atlas

### Port Already in Use

```bash
# Find process using the port
lsof -i :5000  # or :5173 for frontend

# Kill the process
kill -9 <PID>
```

### Module Not Found Errors

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

For support, email your-email@example.com or open an issue in the repository.

## 🙏 Acknowledgments

- Blood donation organizations for inspiration
- Open source community for amazing tools and libraries
- All contributors who help improve this project

---

**Made with ❤️ for saving lives through blood donation**
