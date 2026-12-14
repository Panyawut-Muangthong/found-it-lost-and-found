# 🔍 Found It! — School Lost & Found Full-Stack Web App

A full-stack Lost & Found management platform designed for schools and campuses, enabling students to report lost or found items, upload photos, claim items, leave comments, and allow admins to moderate submissions.

---

## ✨ Key Features
- **Lost & Found Reporting (`POST /api/items`):** Submit `LOST` or `FOUND` reports with item name, category, location, date/time, description, contact info, and image upload (Base64 data URL).
- **Claim & Verification Workflow:** Users can submit item claims (`POST /api/items/:id/claim`) and post comments (`POST /api/items/:id/comments`).
- **Admin Moderation Dashboard:** Protected by header authentication (`x-admin-password`) to verify admin access, approve/reject claims, and delete records.
- **RESTful API:** Clean Express + Mongoose backend serving both the API and static frontend.

---

## 🛠️ Tech Stack
- **Backend:** Node.js, Express `4.19`, MongoDB & Mongoose `8.3`, CORS, dotenv
- **Frontend:** HTML5, CSS3, Vanilla JavaScript

---

## 🚀 Run Locally
1. Create a `.env` file with `MONGODB_URI`, `PORT` (optional, default `5000`), and `ADMIN_PASSWORD`.
2. Install and start:
```bash
git clone https://github.com/Panyawut-Muangthong/Found-it-.git
cd Found-it-
npm install
npm start
```
