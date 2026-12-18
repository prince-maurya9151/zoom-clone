# 🎥 Apna Video Call – Zoom Clone

A full-stack **MERN** video conferencing app built with **WebRTC** and **Socket.io**. Users can register, log in, join a meeting with a meeting code, video call and chat in real time, and see their meeting history.

> Tagline: *Providing Quality Video Call Just Like Quality Education*

---

## ✨ Features

- 🔐 User **registration & login** (bcrypt password hashing + token based auth)
- 📹 **Real-time video calling** using WebRTC (peer-to-peer)
- 💬 **In-meeting chat** with message history for late joiners
- 🔑 **Join with meeting code** (any code creates / joins a room)
- 👤 **Join as Guest** option from the landing page
- 🕘 **Meeting history** – every code you join is saved to your account
- 🔒 Protected routes using a `withAuth` higher-order component
- 📱 Responsive UI built with Material UI (MUI)

---

## 🛠️ Tech Stack

| Layer      | Technologies                                                        |
|------------|---------------------------------------------------------------------|
| Frontend   | React 18, React Router v6, Material UI, Axios, socket.io-client     |
| Backend    | Node.js, Express, Socket.io, Mongoose, bcrypt, cors, http-status    |
| Database   | MongoDB (Atlas)                                                     |
| Realtime   | WebRTC (media) + Socket.io (signaling & chat)                       |


## 🚀 Getting Started

### Prerequisites

- Node.js **v18+**
- npm 
- A MongoDB database (MongoDB Atlas or local)

### 1. Clone the repository

```bash
git clone https://github.com/prince-maurya9151/zoom-clone
cd zoom-clone
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=8000

```

> ⚠️ **Never commit your database credentials.** Add `.env` to `.gitignore` and read the URI in `app.js` with `process.env.MONGO_URI`.

Run the server:

```bash
# development (auto-reload)
npm run dev

# production
npm start
```

The backend runs on `http://localhost:8000`.

### 3. Frontend setup

```bash
cd frontend
npm install
```

Open `src/environment.js` and set the backend URL:

```js
let IS_PROD = false;   // false for local development
const server = IS_PROD
  "http://localhost:8000";

export default server;
```

Start the app:

```bash
npm start
```

The frontend runs on `https://zoom-clone-nyob.onrender.com`.

---

## 🔌 API Reference

**Base URL:** `/api/v1/users`

| Method | Endpoint             | Description                          | Body / Query                              |
|--------|----------------------|--------------------------------------|-------------------------------------------|
| POST   | `/register`          | Create a new account                 | `{ name, username, password }`           |
| POST   | `/login`             | Login and receive a token            | `{ username, password }`                 |
| POST   | `/add_to_activity`   | Save a meeting code to history       | `{ token, meeting_code }`                |
| GET    | `/get_all_activity`  | Get the user's meeting history       | `?token=<token>`                          |

---

## 📡 Socket.io Events

| Event          | Direction        | Description                                                        |
|----------------|------------------|--------------------------------------------------------------------|
| `join-call`    | Client → Server  | Join a room (the meeting path / code)                              |
| `user-joined`  | Server → Client  | Notifies everyone in the room with the updated list of socket IDs  |
| `signal`       | Both             | Relays WebRTC offers / answers / ICE candidates between peers      |
| `chat-message` | Both             | Send / receive chat messages (history is replayed on join)         |
| `user-left`    | Server → Client  | Notifies the room when a participant disconnects                   |

---

## 🧭 App Routes (Frontend)

| Route        | Page                         | Access     |
|--------------|------------------------------|------------|
| `/`          | Landing page                 | Public     |
| `/auth`      | Login / Register             | Public     |
| `/home`      | Enter meeting code           | Logged in  |
| `/history`   | Past meetings                | Logged in  |
| `/:url`      | Video meeting room           | Public (guests allowed) |

---

## 🗄️ Data Models

**User**

| Field      | Type   | Notes                   |
|------------|--------|-------------------------|
| `name`     | String |                         |
| `username` | String | Unique                  |
| `password` | String | bcrypt hash             |
| `token`    | String | Set on login            |

**Meeting**

| Field         | Type   | Notes                       |
|---------------|--------|-----------------------------|
| `user_id`     | String | Username of the user        |
| `meetingCode` | String |                             |
| `date`        | Date   | Defaults to current date    |

---

## 🔮 Future Improvements

- [ ] Use **JWT** with expiry instead of random DB tokens
- [ ] Add TURN server support for users behind strict NATs
- [ ] Screen sharing
- [ ] Mute / camera-off indicators for remote users
- [ ] Auto-generate unique meeting IDs
- [ ] Proper 401 handling for invalid tokens
- [ ] Persist chat messages in the database
- [ ] Unit / integration tests

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **ISC License**.

---

## 🙌 Acknowledgements

Built as part of the Apna College web development course. Thanks to the open-source communities behind React, Express, Socket.io, MUI and WebRTC.