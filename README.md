# PublicSphere

A modern, real-time chat application built with React and Node.js. PublicSphere provides seamless messaging capabilities with instant message delivery, online user tracking, image sharing, and a beautiful user interface.

## 🌟 Features

- **Real-time Messaging**: Instant message delivery using WebSockets (Socket.io)
- **User Authentication**: Secure signup, login, and logout with JWT tokens
- **Profile Management**: Update profile information and upload profile pictures
- **Image Sharing**: Send images in chat messages via Cloudinary integration
- **Online Status**: See which users are currently online
- **Modern UI**: Beautiful interface built with Tailwind CSS and DaisyUI
- **Theme Support**: Multiple themes with dark/light mode support
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **React Router DOM** - Client-side routing
- **Zustand** - State management
- **Socket.io Client** - Real-time communication
- **Axios** - HTTP client
- **Tailwind CSS** - Utility-first CSS framework
- **DaisyUI** - Component library for Tailwind
- **React Hot Toast** - Toast notifications
- **Lucide React** - Icon library

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **Socket.io** - WebSocket library for real-time features
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **Cloudinary** - Image storage and management
- **Cookie Parser** - Cookie handling
- **CORS** - Cross-origin resource sharing

## 📁 Project Structure

```
PublicSphere/
├── backend/                 # Backend server code
│   ├── src/
│   │   ├── controllers/    # Route controllers
│   │   │   ├── auth.controller.js
│   │   │   └── message.controller.js
│   │   ├── lib/            # Utilities and configurations
│   │   │   ├── cloudinary.js
│   │   │   ├── db.js
│   │   │   ├── socket.js
│   │   │   └── utils.js
│   │   ├── middleware/     # Express middleware
│   │   │   └── auth.middleware.js
│   │   ├── models/         # Mongoose models
│   │   │   ├── message.model.js
│   │   │   └── user.model.js
│   │   ├── routes/         # API routes
│   │   │   ├── auth.route.js
│   │   │   └── message.route.js
│   │   └── index.js        # Server entry point
│   ├── package.json
│   └── package-lock.json
│
├── frontend/               # Frontend React application
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   │   ├── AuthImagePattern.jsx
│   │   │   ├── ChatContainer.jsx
│   │   │   ├── ChatHeader.jsx
│   │   │   ├── MessageInput.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── NoChatSelected.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   └── skeletons/  # Loading skeletons
│   │   ├── pages/          # Page components
│   │   │   ├── HomePage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── ProfilePage.jsx
│   │   │   ├── SettingsPage.jsx
│   │   │   └── SignUpPage.jsx
│   │   ├── store/          # Zustand stores
│   │   │   ├── useAuthStore.js
│   │   │   ├── useChatStore.js
│   │   │   └── useThemeStore.js
│   │   ├── lib/            # Utilities
│   │   │   ├── axios.js
│   │   │   └── utils.js
│   │   ├── constants/      # Constants
│   │   ├── App.jsx         # Main app component
│   │   ├── main.jsx        # React entry point
│   │   └── index.css      # Global styles
│   ├── public/             # Static assets
│   ├── dist/               # Production build
│   ├── package.json
│   └── vite.config.js
│
└── package.json            # Root package.json
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher recommended)
- **MongoDB** (local installation or MongoDB Atlas account)
- **Cloudinary Account** (for image storage)
- **npm** or **yarn** package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd PublicSphere
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies (if any)
   npm install

   # Install backend dependencies
   cd backend
   npm install

   # Install frontend dependencies
   cd ../frontend
   npm install
   ```

3. **Environment Variables Setup**

   Create a `.env` file in the `backend` directory:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   NODE_ENV=development
   ```

   **How to get these values:**
   - **MONGODB_URI**: 
     - Local: `mongodb://localhost:27017/publicsphere`
     - Atlas: Create a cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) and get your connection string
   - **JWT_SECRET**: Generate a random secure string (e.g., use `openssl rand -base64 32`)
   - **Cloudinary**: Sign up at [Cloudinary](https://cloudinary.com/) and get your credentials from the dashboard

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd backend
   npm run dev    # Development mode with nodemon
   # or
   npm start      # Production mode
   ```
   The backend server will run on `http://localhost:5000` (or your specified PORT)

2. **Start the Frontend Development Server**
   ```bash
   cd frontend
   npm run dev
   ```
   The frontend will run on `http://localhost:5173`

3. **Access the Application**
   Open your browser and navigate to `http://localhost:5173`

## 📡 API Endpoints

### Authentication Routes (`/api/auth`)

- `POST /api/auth/signup` - Create a new user account
  ```json
  {
    "fullName": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- `POST /api/auth/login` - Login user
  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- `POST /api/auth/logout` - Logout user (requires authentication)

- `GET /api/auth/check` - Check authentication status (requires authentication)

- `PUT /api/auth/update-profile` - Update user profile (requires authentication)
  ```json
  {
    "fullName": "John Updated",
    "profilePic": "base64_encoded_image_or_url"
  }
  ```

### Message Routes (`/api/messages`)

- `GET /api/messages/users` - Get all users for sidebar (requires authentication)

- `GET /api/messages/:id` - Get messages with a specific user (requires authentication)
  - `:id` - Receiver user ID

- `POST /api/messages/send/:id` - Send a message to a user (requires authentication)
  - `:id` - Receiver user ID
  ```json
  {
    "text": "Hello!",
    "image": "base64_encoded_image_or_url" // optional
  }
  ```

## 🔌 Socket.io Events

### Client to Server
- `connection` - Connect to socket server (requires `userId` query parameter)

### Server to Client
- `getOnlineUsers` - Emitted when online users list changes
  - Returns array of online user IDs

## 🎨 Frontend State Management

The application uses **Zustand** for state management with three main stores:

1. **useAuthStore** - Manages authentication state, user data, and online users
2. **useChatStore** - Manages chat messages and selected conversation
3. **useThemeStore** - Manages theme preferences

## 🏗️ Building for Production

1. **Build the Frontend**
   ```bash
   cd frontend
   npm run build
   ```
   This creates an optimized production build in the `frontend/dist` directory.

2. **Start Production Server**
   ```bash
   cd backend
   NODE_ENV=production npm start
   ```
   In production mode, the backend serves the frontend static files.

   Or use the root script:
   ```bash
   npm run build    # Builds both frontend and backend
   npm start        # Starts production server
   ```

## 🔒 Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- Protected routes with middleware
- CORS configuration
- Secure cookie handling
- Input validation and sanitization

## 🌐 Deployment

### Backend Deployment (Heroku, Railway, Render, etc.)

1. Set all environment variables in your hosting platform
2. Ensure MongoDB is accessible (use MongoDB Atlas for cloud database)
3. Deploy the backend folder
4. Update CORS origin in `backend/src/index.js` to your frontend URL

### Frontend Deployment (Vercel, Netlify, etc.)

1. Build the frontend: `cd frontend && npm run build`
2. Deploy the `dist` folder
3. Update API base URL in `frontend/src/lib/axios.js` to your backend URL
4. Update Socket.io server URL in your socket connection code

### Full-Stack Deployment

For platforms like Railway, Render, or DigitalOcean:
1. Deploy the entire project
2. The backend will serve the frontend in production mode
3. Set all environment variables
4. Configure MongoDB connection

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 👨‍💻 Development Tips

- Use `npm run dev` in the backend for hot-reloading with nodemon
- Frontend has Vite HMR (Hot Module Replacement) enabled
- Check browser console and terminal for debugging
- Socket.io connection requires a valid `userId` query parameter
- Profile pictures are stored on Cloudinary, not locally

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running locally, or your Atlas connection string is correct
- Check if `MONGODB_URI` in `.env` is properly set

### Socket.io Connection Issues
- Verify the frontend Socket.io URL matches your backend server
- Check CORS settings in `backend/src/lib/socket.js`
- Ensure `userId` is passed in the socket connection query

### Image Upload Issues
- Verify Cloudinary credentials in `.env`
- Check image file size (Cloudinary has limits)
- Ensure the image is properly base64 encoded

### Port Already in Use
- Change the `PORT` in backend `.env` file
- Update frontend CORS origin if you change the port

## 📧 Support

For support, please open an issue in the GitHub repository.

---

**Built with ❤️ using React, Node.js, and Socket.io**

