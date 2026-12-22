
# Audio Arts Africa Language Academy 🌍

### Making Nigerian Languages Accessible to Everyone.

Audio Arts Africa Language Academy is a digital language-learning platform designed to make Nigerian languages more accessible through online learning.

The platform focuses on languages such as Hausa and other Nigerian languages, helping learners explore and engage with Nigeria's rich linguistic heritage.

🔗 **Live Website:** https://audioartsafricalanguageacademy.vercel.app/

---

## 🎯 Project Overview

This project was developed to support the learning and preservation of Nigerian languages through technology.

It uses a modern frontend and backend architecture, with database and cloud media services to support learning content and audio recordings.

## ✨ Key Capabilities

- Language-learning content management.
- Course and lesson organisation.
- Audio recording and media management.
- Backend API for application data.
- Administrative content management.
- Database-backed application architecture.

## 🛠️ Technologies Used

| Area | Technologies |
|---|---|
| Frontend | Next.js |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Media Storage | Cloudinary |
| Deployment | Vercel, Render |
| Version Control | Git, GitHub |

## 🏗️ Application Architecture

This project uses a monorepo structure:

- `frontend/` – Next.js application deployed on Vercel.
- `backend/` – Express.js API deployed on Render.
- MongoDB Atlas – Database.
- Cloudinary – Audio and media storage.

## 💻 Running Locally

### Prerequisites

- Node.js and npm
- MongoDB Atlas account
- Cloudinary account

### 1. Clone the repository

```bash
git clone https://github.com/muhammadajmalaliyu/audioartsafricalanguageacademy.git
cd audioartsafricalanguageacademy
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
npm install
```

Configure the required environment variables in your `.env` file using the example template.

Start the backend:

```bash
npm run dev
```

### 3. Configure the frontend

Open another terminal:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Visit:

`http://localhost:3000`

For database setup, sample data and administrator configuration, follow the project's environment template and deployment documentation.

## 🚀 Deployment

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas
- Audio and media: Cloudinary

Deployment requires the appropriate environment variables and service configuration.

## 👨‍💻 Developer

**Muhammad Ajmal Aliyu**

Web Application Developer | AI & Prompt Engineering Enthusiast | Digital Solutions Builder

- GitHub: https://github.com/muhammadajmalaliyu
- LinkedIn: https://www.linkedin.com/in/muhammadajmalaliyu/

---

*Building digital solutions that connect people with knowledge, culture and opportunity.*
