# ⬜ Whiteboard-Application

**Whiteboard-Application** features interactive drawing tools, live multi-user editing, and seamless integration across web clients.


---

## 🚀 Features

- **Real-time whiteboard collaboration** using WebSocket (e.g., Socket.IO).
- **User authentication** with JWT for secure session management.
- **Persistent storage**—backend stores board data (rooms, drawings) for retrieval and playback.
- **Fast and responsive UI** built with React, supporting intuitive drawing and editing tools.
- **Scalable client-server architecture**, designed for future enhancements.

---

## 🛠️ Technologies Used

| Layer       | Description                                  |
|-------------|----------------------------------------------|
| **Frontend** | React, CSS/HTML (JSX, component-based UI)    |
| **Backend**  | Node.js, Express (REST APIs, WebSocket)       |
| **Real-time**| Socket.IO or WebSocket-based communication    |
| **Auth**     | JWT (JSON Web Tokens) for auth & access control |

---

## ⚙️ How It Works

1. **Client (React App)** – Users draw, annotate, or erase on the whiteboard interface.
2. **Real-time Sync** – Drawing actions are pushed instantly via WebSocket to maintain all users’ views in sync.
3. **Server (Backend)** – Receives updates, validates JWT, saves whiteboard state, and broadcasts updates.
4. **State Persistence** – The backend persists board sessions, allowing reconnection and continued editing.

---
