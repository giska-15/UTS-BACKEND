# 🖥️ UTS-WEB Backend

Event Management System API menggunakan Express.js, TypeScript, dan Prisma ORM.

---

## 📋 Overview

REST API backend untuk aplikasi Event Management INVOFEST - sistem manajemen acara festival tahunan teknologi informasi dari Universitas Harkat Negeri.

**Tech Stack:**
- **Runtime:** Node.js
- **Framework:** Express.js 5.2.1
- **Language:** TypeScript
- **ORM:** Prisma 7.8.0
- **Database:** SQLite (better-sqlite3)
- **API Format:** REST JSON

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone repository
git clone https://github.com/[username]/uts-web-backend.git
cd uts-web-backend

# Install dependencies
npm install

# Generate Prisma Client
npx prisma generate

# Initialize database
npx prisma db push

# Start development server
npm run dev
```

Server akan berjalan di `http://localhost:3001`

---

## 📁 Project Structure

```
backend/
├── prisma/
│   ├── schema.prisma       # Database schema
│   ├── prisma.config.ts    # Prisma configuration
│   └── dev.db             # SQLite database
├── src/
│   ├── index.ts          # Express app entry point
│   ├── db.ts            # Prisma client instance
│   └── routes/
│       ├── categories.ts  # Category CRUD endpoints
│       ├── pembicara.ts   # Speaker CRUD endpoints
│       └── events.ts     # Event CRUD endpoints
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🔌 API Endpoints

### Categories (Kategori)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/categories` | Get all categories |
| GET | `/api/categories/:id` | Get category by ID |
| POST | `/api/categories` | Create new category |
| PUT | `/api/categories/:id` | Update category |
| DELETE | `/api/categories/:id` | Delete category |

### Speakers (Narasumber)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/pembicara` | Get all speakers |
| GET | `/api/pembicara/:id` | Get speaker by ID |
| POST | `/api/pembicara` | Create new speaker |
| PUT | `/api/pembicara/:id` | Update speaker |
| DELETE | `/api/pembicara/:id` | Delete speaker |

### Events (Acara)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events` | Get all events (with relations) |
| GET | `/api/events/:id` | Get event by ID |
| POST | `/api/events` | Create new event |
| PUT | `/api/events/:id` | Update event |
| DELETE | `/api/events/:id` | Delete event |

### Health Check

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Server health status |

---

## 🗄️ Database Schema

### CategoryEvent
| Field | Type | Description |
|-------|------|-------------|
| id | Int | Primary key, auto-increment |
| name | String | Category name |
| description | String? | Category description |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update timestamp |

### Pembicara
| Field | Type | Description |
|-------|------|-------------|
| id | Int | Primary key, auto-increment |
| name | String | Speaker name |
| role | String | Job title / company |
| email | String | Contact email |
| bio | String? | Speaker biography |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update timestamp |

### Event
| Field | Type | Description |
|-------|------|-------------|
| id | Int | Primary key, auto-increment |
| title | String | Event title |
| description | String | Event description |
| date | DateTime | Event date |
| location | String | Event location |
| categoryId | Int | Foreign key to CategoryEvent |
| pembicaraId | Int | Foreign key to Pembicara |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update timestamp |

---

## 🧪 Testing API

### Using curl

```bash
# Get all categories
curl http://localhost:3001/api/categories

# Create category
curl -X POST http://localhost:3001/api/categories \
  -H "Content-Type: application/json" \
  -d '{"name": "IT Workshop", "description": "Workshop teknologi"}'

# Get all events with relations
curl http://localhost:3001/api/events
```

---

## 📦 Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot-reload |
| `npm run build` | Compile TypeScript to JavaScript |
| `npm start` | Start production server |
| `npx prisma generate` | Generate Prisma Client |
| `npx prisma db push` | Push schema to database |
| `npx prisma db seed` | Seed database with sample data |

---

## 👨‍💻 Author

**Giska Aura Muhamad Prasetyo**
- NIM: 24090055
- Prodi: D4 Teknik Informatika
- Semester: 4 / Kelas: 4B
- Mata Kuliah: Pemrograman Web 2

---

## 📄 License

Copyright © 2025 INVOFEST. All Rights Reserved.