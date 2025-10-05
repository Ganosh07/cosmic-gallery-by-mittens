# 🌌 Cosmic Gallery

> **Explore the universe, one pixel at a time — Cosmic Gallery lets you zoom, pan, and annotate NASA’s gigapixel space imagery with a Google Maps–like experience.**

---

## 🚀 Live Demo

[![Open Cosmic Gallery](https://img.shields.io/badge/Demo-Open%20App-blue?logo=nasa)](https://cosmic-gallery-vcity55.public.builtwithrocket.new/)

**Try Cosmic Gallery now:**  
🔗 [https://cosmic-gallery-vcity55.public.builtwithrocket.new/](https://cosmic-gallery-vcity55.public.builtwithrocket.new/)

---

## ✨ Overview

Cosmic Gallery is a modern web application designed to make NASA’s gigapixel and terapixel astronomy images accessible, interactive, and collaborative. Users can deeply zoom, pan, and annotate breathtaking space imagery using an intuitive Google Maps–like interface.

---

## 🚩 Problem Statement

> NASA publishes vast high-resolution imagery that’s hard for students and the public to explore. Cosmic Gallery solves this by making gigapixel datasets interactive, educational, and collaborative.

---

## 🎯 Features

- 🌠 **Google Maps–style zoom & pan** via OpenSeadragon
- 📝 **Annotation tools** for collaborative discovery
- 🗃️ **Gallery browsing** with search & filtering
- 👥 **User authentication** (JWT-based, extensible to OAuth)
- 💬 **Discussions & comments** on images and regions
- 🗄️ **Robust backend** with FastAPI & PostgreSQL
- 📤 **RESTful API** for easy integrations

---

## 🧑‍💻 Tech Stack

| Layer     | Technology                        |
|-----------|-----------------------------------|
| Frontend  | Next.js (React + TypeScript)      |
| UI        | Tailwind CSS                      |
| Zoom      | OpenSeadragon                     |
| Backend   | FastAPI (Python)                  |
| Database  | PostgreSQL                        |
| Auth      | JWT (expandable to OAuth)         |
| Infra     | Docker (recommended)              |

---

## 🏗️ Architecture Summary

```
Cosmic Gallery
├── frontend/   # Next.js app: UI, zoom, annotation tools
│   └── components/, pages/, styles/, public/
├── backend/    # FastAPI: REST API, image metadata, user & annotation mgmt
│   └── app/, models/, api/, db/
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Setup Instructions

### 1. Prerequisites

- Node.js (v18+)
- Python (3.9+)
- PostgreSQL (14+)
- (Recommended) Docker & Docker Compose

---

### 2. Clone the Repository

```bash
git clone https://github.com/mittens/cosmic-gallery.git
cd cosmic-gallery
```

---

### 3. Frontend Setup (Next.js)

```bash
cd frontend
npm install
npm run dev
```
- Access at `http://localhost:3000`

---

### 4. Backend Setup (FastAPI)

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Run migrations (if using Alembic)
alembic upgrade head
uvicorn app.main:app --reload
```
- API runs at `http://localhost:8000`

---

### 5. Database Setup (PostgreSQL)

- Create a database named `cosmic_gallery`
- Update `.env` files in both `frontend` and `backend` with your DB credentials

---

### 6. Docker Compose (Optional, Recommended)

```bash
docker-compose up --build
```

---

### 7. Try the Live Demo

You can explore Cosmic Gallery instantly without any setup:

👉 **[Live App](https://cosmic-gallery-vcity55.public.builtwithrocket.new/)**

---

## 🌱 Future Enhancements

- 🔍 Advanced search & filtering
- ⚡ Real-time collaborative annotations
- 🛰️ NASA live feed integration
- 🧠 AI-powered image tagging
- 📱 Mobile app (React Native)
- 🏷️ Internationalization (i18n)
- 🗺️ Multi-layer map support

---

## 📜 License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

---

## 🏷️ Tags

`nasa`, `space`, `education`, `fastapi`, `nextjs`, `react`, `openseadragon`, `data-visualization`

---

## 🙌 Contributing

Pull requests and issues are welcome! Please read our [CONTRIBUTING.md](CONTRIBUTING.md) guidelines.

---

## 💫 Cosmic Gallery — Explore the universe, one pixel at a time!