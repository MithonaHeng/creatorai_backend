# ⚙️ AI YouTube Shorts Automation — Backend

> Spring Boot backend for an AI-powered YouTube Shorts automation platform.

## 📌 Overview

This repository contains the backend API and services for the AI YouTube Shorts Automation Platform.

The backend handles:

* 🔐 Authentication and authorization
* 👤 User management
* 📺 YouTube channel management
* 💡 AI idea generation
* 🔎 Topic research
* ✍️ Script generation
* 🎙️ Voice generation
* 🎬 Video processing
* 📤 YouTube publishing
* 📈 Analytics
* 🤖 AI performance analysis
* ⚙️ Background jobs

## 🛠️ Tech Stack

* Java 21+
* Spring Boot
* Spring Security
* Spring Data JPA
* PostgreSQL
* Redis
* Maven
* Docker
* FFmpeg
* REST API
* OAuth 2.0

## 🏗️ Architecture

```text
                    REST API
                       │
                       ▼
                Spring Boot
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   PostgreSQL        Redis       External APIs
        │              │              │
        │          Job Queue      AI APIs
        │                         YouTube API
        │                         TTS APIs
        │
        └──────────────┬──────────────┘
                       │
                    FFmpeg
                       │
                 Video Storage
```

## 📁 Project Structure

```text
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── yourapp/
│   │           ├── config/
│   │           ├── controller/
│   │           ├── dto/
│   │           ├── entity/
│   │           ├── exception/
│   │           ├── repository/
│   │           ├── security/
│   │           ├── service/
│   │           └── YourApplication.java
│   │
│   └── resources/
│       ├── application.yml
│       └── db/
│
└── test/
```

## 🗄️ Main Entities

```text
User
 │
 └── Channel
      │
      ├── Idea
      │    └── Research
      │
      ├── Script
      │
      └── Video
           ├── Scene
           ├── Asset
           ├── Audio
           ├── Publishing
           └── Analytics
```

## 🔌 API Modules

```text
/api/auth
/api/users
/api/channels
/api/ideas
/api/research
/api/scripts
/api/videos
/api/assets
/api/publishing
/api/analytics
/api/ai
```

## ⚙️ Getting Started

### Prerequisites

* Java 21+
* Maven
* PostgreSQL
* Redis
* FFmpeg
* Docker
* Git

### Clone

```bash
git clone https://github.com/YOUR_USERNAME/youtube-shorts-backend.git

cd youtube-shorts-backend
```

### Environment Variables

Create `.env` based on `.env.example`.

```env
DATABASE_URL=
DATABASE_USERNAME=
DATABASE_PASSWORD=

REDIS_HOST=localhost
REDIS_PORT=6379

AI_API_KEY=

YOUTUBE_CLIENT_ID=
YOUTUBE_CLIENT_SECRET=

STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
```

Never commit real API keys or secrets.

### Run with Maven

```bash
./mvnw spring-boot:run
```

Windows:

```bash
mvnw.cmd spring-boot:run
```

API:

```text
http://localhost:8080
```

## 🐳 Docker

Start infrastructure:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

## 🧪 Testing

```bash
./mvnw test
```

## 🔄 Main Content Pipeline

```text
Idea
 ↓
Research
 ↓
Script
 ↓
Voice
 ↓
Visuals
 ↓
Captions
 ↓
FFmpeg
 ↓
Video
 ↓
YouTube
 ↓
Analytics
 ↓
AI Analysis
```

## 📌 Status

🚧 **In Development**

## 🎯 Why This Project Exists

To build a complete AI-powered content system from scratch — and along the way, learn AI tools, app development, video processing, and data analytics.

## 🔗 Related Repositories

- **Frontend:** [React Dashboard](https://github.com/MithonaHeng/creatorai_frontend)
- **Backend:** [Spring Boot API](https://github.com/MithonaHeng/creatorai_backend)

---

## 👨‍💻 Author

Mithona Heng — Full-Stack Developer | AI Engineer

- GitHub: `https://github.com/MithonaHeng`
- LinkedIn: `https://linkedin.com/in/mithona-heng`

---

⭐ If you find this project useful, consider giving it a star!
