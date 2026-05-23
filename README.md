# UTS-WEB Backend

Express + TypeScript + Prisma backend for INVOFEST Event Management System.

## Setup

```bash
# Install dependencies
npm install

# Generate Prisma client
npx prisma generate

# Initialize database (if needed)
npx prisma db push
```

## Running

```bash
# Development mode
npm run dev

# Production build
npm run build
npm start
```

## API Endpoints

- `GET http://localhost:3001/api/categories` - List all categories
- `GET http://localhost:3001/api/pembicara` - List all pembicara (speakers)
- `GET http://localhost:3001/api/events` - List all events

## Tech Stack

- Express 5.2.1
- TypeScript
- Prisma 7.8.0 with better-sqlite3
- CORS enabled for frontend ports 5175, 5173