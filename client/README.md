# LearnX - Community Learning Platform

![Login Screen](Snapshots/Login.jpg)

## Overview

LearnX is a full-stack community-driven learning platform that enables students, educators, mentors, and professionals to collaborate through topic-based communities.

The platform allows users to create communities, start discussion threads, share educational resources, and interact through comments, providing an engaging environment for collaborative learning and knowledge sharing.

---

## Features

* 🔐 User Authentication using JWT
* 👥 Create and Join Learning Communities
* 💬 Discussion Threads
* 📝 Comment on Community Discussions
* 📚 Share Educational Resources
* 👨‍🏫 Teacher & Student Collaboration
* 🌐 Community-based Learning Environment
* 📱 Responsive User Interface
* ⚡ RESTful API Architecture

---

## Tech Stack

### Frontend

* React.js
* Redux
* React Router
* Axios
* Semantic UI React

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Passport.js
* JWT Authentication

---

## Project Structure

```text
LearnX
│
├── client/              # React Frontend
├── config/              # Configuration Files
├── models/              # MongoDB Models
├── routes/              # API Routes
├── Snapshots/           # Project Images
├── server.js            # Express Server
└── package.json
```

---

## Prerequisites

Before running the project, install:

* Node.js (Recommended: v18.x)
* MongoDB Community Server
* Git

---

## Installation

### Clone Repository

```bash
git clone https://github.com/pallavimshr/LearnX.git
cd LearnX
```

### Install Backend Dependencies

```bash
npm install
```

### Install Frontend Dependencies

```bash
cd client
npm install
cd ..
```

---

## Database Configuration

Create the following file:

```text
config/secrets.js
```

Add the following configuration:

```javascript
module.exports = {
    token: "your-secret-key",
    mongo_connection: "mongodb://127.0.0.1:27017/learnx"
};
```

Make sure MongoDB Server is running before starting the application.

---

## Run the Application

### Start Backend

```bash
npm start
```

Backend runs on:

```
http://localhost:3001
```

### Start Frontend

Open another terminal:

```bash
cd client
npm start
```

Frontend runs on:

```
http://localhost:3000
```

---

## Dependencies

### Backend

* Express.js
* Mongoose
* Passport.js
* JSON Web Token (JWT)
* Body Parser
* Bcrypt.js
* Nodemon

### Frontend

* React
* Redux
* React Router
* Axios
* Semantic UI React

---

## Future Enhancements

* Live collaborative sessions
* Real-time notifications
* File sharing support
* Advanced search functionality
* Community moderation tools
* Mobile responsiveness improvements

---

## License

This project is developed for educational and learning purposes.
