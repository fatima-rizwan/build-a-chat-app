<div align="center">

# 💬 Real-Time Chat App

### Node.js • WebSockets • JavaScript

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=for-the-badge&logo=websocket&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
[![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white)](https://www.freecodecamp.org/)

A real-time multi-client chat application powered by WebSocket communication.

</div>

---

## 📌 About the Project

This project is part of the **freeCodeCamp Back End Development and APIs Certification**.

The application implements a real-time chat server using Node.js and WebSockets. Multiple clients can connect, exchange messages, and receive system notifications when users join or leave the chat.

## ✨ Features

- Real-time communication between multiple clients.
- WebSocket server using the `ws` package.
- Username-based chat connections.
- Broadcast messages to all connected clients.
- System notifications when users join or leave.
- HTTP server to serve the chat interface.

## 🛠️ Technologies Used

<div align="center">

| Technology | Purpose |
|:---:|:---|
| Node.js | JavaScript runtime |
| HTTP | Server creation |
| WebSocket | Real-time communication |
| ws | WebSocket server implementation |
| JavaScript | Server-side logic |
| HTML & CSS | Chat interface |

</div>

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/fatima-rizwan/build-a-chat-app.git
```

Navigate to the project directory:

```bash
cd build-a-chat-app
```

Install dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

Open the chat application in your browser:

```text
http://localhost:3001
```

## 💡 How It Works

1. The HTTP server serves the chat application's HTML page.
2. Clients connect to the WebSocket server with a username.
3. A system notification is broadcast when someone joins.
4. Chat messages are sent and broadcast to all connected clients.
5. A system notification is broadcast when someone disconnects.

## 📡 Message Structure

**Chat message:**

```json
{
  "type": "chat",
  "username": "Fatima",
  "text": "Hello everyone!"
}
```

**System notification:**

```json
{
  "type": "system",
  "text": "Fatima joined"
}
```

---

<div align="center">

### 🎓 Certification Project

Built with ❤️ by **Fatima Rizwan**

[GitHub Profile](https://github.com/fatima-rizwan)

</div>
