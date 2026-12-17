# 📋 Notion Board — To-Do List & Reminder App

A full-stack task management and reminder web application featuring a Notion-style Kanban board (Frontend) and a background Node.js service for email notifications (Backend), deployed with Docker and Vercel.

**Live demo:** https://todo-fatime.vercel.app

## ✨ Key Features

* **Kanban Workflow:** Organize tasks across stages with a clean Notion-inspired board interface.
* **Email Reminders:** Automated background notifications handled by a Node.js service.
* **Cloud & Container Ready:** Includes `docker-compose.yml` for local orchestration and `vercel.json` for web deployment.

## 🛠 Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** Node.js (email notification service)
* **Database & Services:** Supabase / Firebase
* **Deployment & Tooling:** Vercel, Docker, Docker Compose, Git

## 📁 Project Structure

* `frontend/` — Kanban board interface and client logic
* `backend/` — Node.js email notification service
* `docker-compose.yml` — Multi-service container setup
* `vercel.json` — Vercel deployment configuration

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/fatimegurdal2/todo.git
   cd todo
   ```

2. **Add the environment variables:** copy `backend/.env.example` to `backend/.env` and fill in your own Supabase and email settings.

3. **Start the app with Docker Compose:**
   ```bash
   docker compose up -d --build
   ```
   The frontend runs at http://localhost:8080 and the reminder service at http://localhost:5001.

## 👩‍💻 Author

**Fatime Gürdal** · [GitHub](https://github.com/fatimegurdal2) · [LinkedIn](https://www.linkedin.com/in/fatimegurdal2)
