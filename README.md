# Full Stack AI Recipe Platform with Next JS, Neon DB, Tailwind, Strapi, Arcjet, Shadcn UI Tutorial 

# Servd - AI Recipes Platform

## 🚀 How to Run the App

You need **2 terminals** running at the same time.

### Terminal 1 — Backend (Strapi)
```bash
cd backend
npm install
npm run develop
```

### Terminal 2 — Frontend (Next.js)
```bash
cd frontend
npm install
npm run dev
```

Then open your browser and go to:
```
http://localhost:3000
```

## ⚙️ Environment Variables

Create a `.env.local` file inside the `frontend` folder:
```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_STRAPI_URL=http://localhost:1337
STRAPI_API_TOKEN=
GEMINI_API_KEY=
ARCJET_KEY=
UNSPLASH_ACCESS_KEY=
```

Create a `.env` file inside the `backend` folder:
```env
HOST=0.0.0.0
PORT=1337
APP_KEYS=
API_TOKEN_SALT=
ADMIN_JWT_SECRET=
TRANSFER_TOKEN_SALT=
JWT_SECRET=
ENCRYPTION_KEY=
```

