# Prism Multimedia — Express Backend API

Full-Stack Node.js & Express backend API for Prism Multimedia application and admin management console.

## ✨ Features
- **Centralized Database**: Course catalog, 47 blogs, alumni, placements, testimonials, student works, software tools, and leads.
- **Inquiries & Form Capture Pipeline**: Unified lead intake endpoint (`POST /api/inquiries`) capturing submission origin, form type, page URL, and timestamps.
- **Admin Authentication**: JWT-backed secure login with default credentials.
- **File & Media Uploads**: Multer disk storage for student work submissions and blog featured images.
- **Local Static Media**: High-performance static serving for all `/images` and `/uploads`.
- **Zero-Config Permissive CORS**: Preflight `OPTIONS` handling for cross-origin requests from `https://prismdemo5.aivolv.tech`.

---

## 🚀 One-Click Deploy to Render

1. Create a **New Web Service** on [Render.com](https://render.com).
2. Connect this repository (`https://github.com/pravinDevabhatini/testing-prism.git`).
3. Set the following Build & Start commands:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Add Environment Variables:
   - `PORT` = `5000`
   - `FRONTEND_URL` = `https://prismdemo5.aivolv.tech`
   - `JWT_SECRET` = `prism_multimedia_production_secret_key_2026`

---

## 🔑 Default Admin Credentials
- **Email**: `admin@prismmultimedia.com` *(or `admin`)*
- **Password**: `admin` *(or `prism@2026`)*

---

## 📡 API Endpoints
- `GET /` — API Status & Health Check
- `GET /api/stats` — Live application & inquiries metrics
- `POST /api/auth/login` — Admin login
- `GET /api/courses` — Courses list
- `GET /api/blogs` — Blogs list
- `GET /api/inquiries` — List inquiries with filter/search
- `POST /api/inquiries` — Public form & modal submission
- `PUT /api/inquiries/:id` — Update lead status (`New`, `In Progress`, `Contacted`, `Converted`, `Archived`)
- `POST /api/upload` — Multipart file upload
