# Parth Foundation — Backend Setup Guide

## 📁 Folder Structure
```
parth-backend/
├── server.js          ← Main backend server
├── package.json       ← Dependencies
├── parth_foundation.db← SQLite database (auto-created on first run)
└── public/            ← All website files go here
    ├── index.html
    ├── admin.html
    ├── donations.html
    └── volunteers.html
```

## 🚀 How to Run (Step by Step)

### 1. Install Node.js
Download from: https://nodejs.org (version 18 or higher)

### 2. Install dependencies
Open terminal in the `parth-backend` folder and run:
```
npm install
```

### 3. Start the server
```
node server.js
```

### 4. Open your website
- Website:     http://localhost:3000
- Admin Panel: http://localhost:3000/admin.html

## 🔑 Default Admin Login
- **Username:** admin
- **Password:** admin123

> Change this after first login by editing the database or adding a change-password API.

## 🗄️ Database Tables

| Table        | Stores                                      |
|--------------|---------------------------------------------|
| `admins`     | Admin login credentials                     |
| `volunteers` | Volunteer applications (name, skills, etc.) |
| `donations`  | Donor records + total amounts               |
| `contacts`   | Contact form messages                       |
| `sessions`   | Login session tokens (auto-expires 24h)     |

## 📡 API Endpoints

### Public (no login needed)
| Method | URL                         | Purpose                        |
|--------|-----------------------------|--------------------------------|
| POST   | /api/volunteers             | Submit volunteer application   |
| POST   | /api/donations              | Submit donation record         |
| POST   | /api/contacts               | Submit contact message         |
| GET    | /api/donations/summary?email=X | Get donor's total history   |

### Admin (requires login token)
| Method | URL                          | Purpose                     |
|--------|------------------------------|-----------------------------|
| POST   | /api/admin/login             | Login → returns token       |
| POST   | /api/admin/logout            | Logout                      |
| GET    | /api/admin/stats             | Dashboard stats             |
| GET    | /api/admin/volunteers        | List all volunteers         |
| PUT    | /api/admin/volunteers/:id    | Approve/reject volunteer    |
| DELETE | /api/admin/volunteers/:id    | Delete volunteer            |
| GET    | /api/admin/donations         | List all donations + totals |
| PUT    | /api/admin/donations/:id     | Verify/fail donation        |
| DELETE | /api/admin/donations/:id     | Delete donation             |
| GET    | /api/admin/contacts          | List all messages           |
| PUT    | /api/admin/contacts/:id      | Mark message as read        |

## 🌐 Deploy Online (Optional)
To put this online, you can deploy to:
- **Railway.app** — free, simple Node.js hosting
- **Render.com** — free tier available
- **VPS** — run `node server.js` on any server

For production, set environment variable:
```
PORT=80 node server.js
```
# parth
