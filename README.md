# 💬 MERN Real-Time Chat Application (Socket.io)

A full-stack **real-time chat application** built with the **MERN
stack** that enables users to send and receive messages instantly using
**Socket.io**.\
The platform includes **secure authentication, real-time messaging,
typing indicators, and online/offline status tracking**.

------------------------------------------------------------------------

# 🚀 Features

## 💬 Real-Time Messaging

-   Instant message delivery using **Socket.io**
-   Live communication between users
-   Message read/seen functionality

## 👤 User Authentication

-   Custom **JWT-based authentication**
-   Secure signup and login system
-   Protected routes for authenticated users

## 📂 Chat Management

-   Chat sidebar with user list
-   Retrieve previous messages
-   Message history stored in MongoDB

## 🟢 Online / Offline Status

-   Shows which users are online
-   Real-time status updates

## ⌨️ Typing Indicators

-   Displays typing status in chats

## 📱 Responsive Interface

-   Fully responsive chat UI built with Tailwind CSS
-   Optimized for desktop and mobile devices

------------------------------------------------------------------------

# 🛠 Tech Stack

## Frontend

-   React.js (Vite)
-   Tailwind CSS
-   React Router

## Backend

-   Node.js
-   Express.js

## Database

-   MongoDB

## Real-Time Communication

-   Socket.io

## Authentication

-   JWT (JSON Web Token)

------------------------------------------------------------------------

# 🏗 System Architecture

    Frontend (React + Vite)
            │
            │ REST APIs + WebSockets
            ▼
    Backend (Node.js + Express)
            │
            ▼
    MongoDB Database
            │
            ├── User Authentication
            ├── Message Storage
            └── Chat Room Management

------------------------------------------------------------------------

# 📂 Project Structure

    CHAT-APP
    │
    ├── client
    │   ├── src
    │   │   ├── assets
    │   │   ├── components
    │   │   ├── lib
    │   │   ├── pages
    │   │   ├── App.jsx
    │   │   ├── main.jsx
    │   │   └── index.css
    │
    ├── server
    │   ├── controller
    │   ├── lib
    │   ├── middleware
    │   ├── model
    │   ├── routes
    │   ├── server.js
    │
    └── README.md

------------------------------------------------------------------------

# 📡 API Endpoints

## 👤 User Routes

  Method   Endpoint               Description
  -------- ---------------------- ----------------------
  POST     /user/signup           Register new user
  POST     /user/login            Login user
  PUT      /user/update-profile   Update user profile
  GET      /user/check            Check authentication

Example:

``` javascript
userRouter.post("/signup", singup);
userRouter.post("/login", login);
userRouter.put("/update-profile", protectRoute, updateProfile);
userRouter.get("/check", protectRoute, checkAuth);
```

------------------------------------------------------------------------

## 💬 Message Routes

  Method   Endpoint             Description
  -------- -------------------- ---------------------------
  GET      /messages/users      Get users for sidebar
  GET      /messages/:id        Get conversation messages
  PUT      /messages/mark/:id   Mark message as seen
  POST     /messages/send/:id   Send new message

Example:

``` javascript
messageRouter.get("/users", protectRoute, getUsersForSidebar);
messageRouter.get("/:id", protectRoute, getMessages);
messageRouter.put("/mark/:id", protectRoute, markMessageAsSeen);
messageRouter.post("/send/:id", protectRoute, sendMessage);
```

------------------------------------------------------------------------

# ⚙️ Installation

## Clone Repository

    git clone https://github.com/keshav62/RealTime-Chat-Application-.git

------------------------------------------------------------------------

## Install Dependencies

### Backend

    cd server
    npm install

### Frontend

    cd client
    npm install

------------------------------------------------------------------------

# 🔑 Environment Variables

Create `.env` file in **server folder**

    MONGO_URI=your_mongodb_connection
    JWT_SECRET=your_jwt_secret
    PORT=5000

------------------------------------------------------------------------

# ▶️ Run Application

### Start Backend

    npm run server

### Start Frontend

    npm run dev

------------------------------------------------------------------------

# 🔮 Future Improvements

-   Group chats
-   Media/file sharing
-   Message reactions
-   Push notifications
-   Video and voice calls (WebRTC)

------------------------------------------------------------------------

# 👨‍💻 Author

**Keshav Singh**\
Full Stack Developer \| MERN Stack \| Real-Time Applications

------------------------------------------------------------------------

# ⭐ Support

If you like this project, give it a ⭐ on GitHub.

