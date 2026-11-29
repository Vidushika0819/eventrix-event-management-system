# 🚀 Eventrix – University Event Management Platform

**Eventrix** is a full-stack MERN application for planning, registering for, and managing university events, with separate experiences for **Admins**, **Organizers** and **Students**.

> Original team repository: [mihiran13/Itpm_Eventrix](https://github.com/mihiran13/Itpm_Eventrix)

## 🌟 Features

### 🛠️ Admin
- User management (change roles, create/delete organizers) and category management
- Admin dashboard statistics

### 📅 Organizer
- Create, edit and manage events with image uploads (Cloudinary)
- Session management (multiple sessions per event)
- View event registrations and **check attendees in**
- Organizer dashboard, announcements and surveys

### 🎓 Student
- Browse, search and save events
- Event registration (with a payment simulation page) and "My Registrations" with QR code
- Social feed, schedule, notifications and surveys

## 💻 Tech Stack

**Frontend:** React (Create React App), React Router, Axios, Formik + Yup, Recharts, Framer Motion, React Hot Toast, QR code generation/scanning, jsPDF, Context API (`AuthContext`), plain CSS

**Backend:** Node.js, Express, MongoDB with Mongoose, JWT, Google OAuth 2.0 (Passport.js / Google Auth Library), Cloudinary (Multer), Nodemailer

**Security:** Helmet, `express-rate-limit`, `xss-clean`, `express-validator`, bcrypt

**Testing / CI:** Playwright end-to-end tests (`frontend/e2e-tests`: auth, admin, organizer, student and event flows) run by a **GitHub Actions** workflow (`.github/workflows/playwright.yml`). Jest and Supertest are installed for the backend.

## 👥 Team & Contributions
| Member | Role | Responsibilities |
| :--- | :--- | :--- |
| **Yositha Mihiran** | Project Lead / Backend | Core API, Admin Security, System Architecture |
| **Vidushika Madhushani** | Organizer Flow (Frontend + Backend) | Organizer dashboard, event & session management, registrations and attendee tracking (React UI and Express APIs) |
| **O.K.D. Sithmi Kaushalya** | UX / Frontend | Student Portal, Registration Flow, Social Feed |

## 📁 Project Structure
```
├── backend/
│   ├── config/  controllers/  middleware/  models/  routes/  utils/
│   └── server.js
├── frontend/
│   ├── e2e-tests/        # Playwright tests
│   └── src/ (pages/, components/, context/, services/)
└── .github/workflows/playwright.yml
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ (CI uses Node 20)
- MongoDB (Atlas or local)
- Cloudinary account (image uploads) and Google OAuth credentials (Google sign-in)

### 1. Clone
```bash
git clone https://github.com/Vidushika0819/eventrix-event-management-system.git
cd eventrix-event-management-system
```

### 2. Backend (runs on port 5000 by default)
```bash
cd backend
npm install
```
Create `backend/.env`:
```
PORT=5000
NODE_ENV=development
MONGODB_URI=
JWT_SECRET=
JWT_EXPIRE=
JWT_COOKIE_EXPIRE=
CLIENT_URL=http://localhost:3000
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=
SMTP_HOST=
SMTP_PORT=
SMTP_EMAIL=
SMTP_PASSWORD=
FROM_EMAIL=
FROM_NAME=
```
```bash
npm run dev
```

### 3. Frontend (runs on port 3000)
Create `frontend/.env`:
```
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_GOOGLE_CLIENT_ID=
```
```bash
cd ../frontend
npm install
npm start
```

### 4. Run end-to-end tests
```bash
cd frontend
npx playwright install chromium
npm run test:e2e
```

## 📄 License
MIT License. See `LICENSE`.
