<div align="center">

# LiveMeetAI

**Full-stack video conferencing app with real-time Socket.IO signaling, audio transcription, and AI-powered meeting summaries.**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat-square&logo=socketdotio&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

</div>

---

## Features

- **Real-time video meetings** powered by WebRTC signaling over Socket.IO (`socketManager.js`)
- **User authentication & meeting history** backed by Express, MongoDB/Mongoose, and `bcrypt`
- **AI meeting transcription & summaries** integrating AssemblyAI (`assemblyAI.service.js`) and Google Gemini (`gemini.service.js`)
- **Modern React frontend** built with Vite, React Router, and Material UI (`@mui/material`)

---

## Project Structure

```text
LiveMeetAI/
├── backend/
│   └── src/
│       ├── app.js                 # Express + Socket.IO server entrypoint
│       ├── controller/            # Meeting, user, and socket controllers
│       ├── models/                # Mongoose schemas (User, Meeting, Summary)
│       ├── routes/                # /api/v1/users & /api/v1/meetings
│       └── services/              # AssemblyAI & Gemini services
└── frontend/
    └── src/
        ├── contexts/              # AuthContext
        ├── pages/                 # Landing, Auth, Home, VideoMeet, History, MeetingSummary
        └── styles/                # Component styles
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- MongoDB connection URI
- API keys for AssemblyAI and Google Gemini (for transcription & summaries)

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
# Add your AssemblyAI and Gemini API keys as referenced in src/services/
```

Start the backend server:

```bash
npm run dev
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## License

Licensed under the [MIT License](LICENSE).
