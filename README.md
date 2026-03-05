# E‑Cell Dashboard

> A full-stack web application developed for an Entrepreneurship Cell (E‑Cell). It offers a real-time dashboard where participants can view a leaderboard, browse upcoming events, and receive notifications. Administrators have dedicated tools for managing content, all secured with authentication and role‑based authorization.

---

## 🚀 Features

### 🧑‍🤝‍🧑 Participant‑Facing

- ✅ View real-time leaderboard rankings
- 📅 Browse upcoming events with full details
- 🔔 Receive announcements and reminders via notifications
- 🔐 Sign up / log in with JWT authentication

### 🛠️ Admin‑Facing

- ➕ Add, modify, or remove leaderboard entries
- 🗓️ Create, edit, or delete events
- 📣 Send and revoke notifications
- 🔒 Access restricted to admin users via role-based authorization

### 🛡️ Security & Infrastructure

- 🔑 Passwords hashed with **bcrypt**
- 🧾 Token-based authentication with **JWT**
- 🌐 RESTful API built with **Node.js** and **Express**
- 🗄️ MongoDB database accessed via **Mongoose**
- 💻 Frontend implemented using **React** and **Tailwind CSS**

---

## 🛠️ Tech Stack

| Layer    | Technologies                   |
| -------- | ------------------------------ |
| Frontend | React, Tailwind CSS, Vite, JSX |
| Backend  | Node.js, Express               |
| Database | MongoDB (Mongoose)             |
| Auth     | bcrypt, jsonwebtoken (JWT)     |
| Other    | axios/fetch, dotenv, cors      |

---

## 📦 Getting Started

### Prerequisites

- Node.js (>=14.x)
- npm or yarn
- MongoDB instance (local or Atlas)

### Installation

the project has two separate packages — **backend** and **frontend**.

#### Backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` with the following (example):

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the server:

```bash
npm start
```

#### Frontend

```bash
cd frontend
npm install
```

Create a `.env` file in `frontend/` if needed (API base URL, etc.).

Start the development client:

```bash
npm run dev
```

Visit `http://localhost:3000` (or as indicated by Vite) to view the app.

---

## 📁 Project Structure

```
backend/
  ├─ config/          # configuration helpers (db, auth, etc.)
  ├─ controllers/     # request handlers
  ├─ models/          # Mongoose schemas
  ├─ routes/          # express routers (if any)
  └─ server.js        # entry point
frontend/
  ├─ src/
  │   ├─ components/  # reusable UI pieces
  │   └─ pages/        # route-level components
  └─ ...
```

---

## 📚 Usage

- Open the frontend and register as a participant or log in as an admin
- Use the dashboard to browse events, notifications, and leaderboards
- Admins can navigate to their panel (`/admindashboard`) to manage content

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/awesome-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/awesome-feature`)
5. Open a Pull Request

Please follow conventional commit style and write clear, descriptive PRs.

---

## 📝 License

This project is licensed under the [MIT License](LICENSE) – feel free to use, modify, and distribute!

---

> Happy coding! 😊
