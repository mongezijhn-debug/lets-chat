# lets-chat
A Progressive Web App (PWA) chat platform that works on desktop and mobile — built with React and Node.js
# Let's Chat 🚀

[![Frontend](https://img.shields.io/badge/Frontend-React-blue?logo=react)](https://lets-chat-frontend.onrender.com)  
[![Backend](https://img.shields.io/badge/Backend-Node.js-green?logo=node.js)](https://lets-chat-backend.onrender.com)  
[![Database](https://img.shields.io/badge/Database-PostgreSQL-blue?logo=postgresql)](https://render.com)  
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

**Let's Chat** is a full-stack Progressive Web App (PWA) for real-time messaging.  
Installable on mobile and desktop, with optional features like Redis, S3 file uploads, and admin moderation.

---

## Features

- Real-time messaging
- JWT Authentication
- PWA support (installable like an app)
- Optional Redis pub/sub for scaling
- Optional AWS S3 file uploads
- Admin moderation dashboard

---

## Demo

- **Frontend:** [https://lets-chat-frontend.onrender.com](https://lets-chat-frontend.onrender.com)  
- **Backend API:** [https://lets-chat-backend.onrender.com](https://lets-chat-backend.onrender.com)  

> *Replace these URLs with your Render URLs after deployment.*

---

## Tech Stack

- **Frontend:** React, Vite, PWA
- **Backend:** Node.js, Express
- **Database:** PostgreSQL
- **Optional:** Redis, AWS S3
- **Deployment:** Render.com

---

## Quick Start

### Backend
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with DATABASE_URL and JWT_SECRET
node server.js
