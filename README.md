# BioTech PWA — Smart Farm & Crop Monitoring

Progressive Web App (PWA) prototype for agricultural crop monitoring with an integrated **AI assistant (Gaia AI)** powered by **Groq LLMs**, built with **Next.js 15**, **React**, **TypeScript**, **Tailwind CSS**, and **Firebase Firestore**.

**Live Demo:** https://biotech-app.vercel.app

---

## Tech Stack

- **Framework:** Next.js 15 (App Router), React, TypeScript
- **UI & Visualization:** Tailwind CSS, Radix UI (`shadcn/ui`), Framer Motion (`motion`), Recharts, Lucide Icons
- **Forms & Validation:** React Hook Form + Zod
- **Backend & Data:** Next.js Route Handlers (`/api/*`), Firebase Firestore, `bcrypt`
- **AI Assistant:** Groq SDK (`services/gaia-ai`)
- **PWA:** `next-pwa`

---

## Key Features & API Routes

- **Crop Monitoring CRUD (`/api/crop`, `/api/crop/[id]`):** Track and manage crop records stored in Firestore, visualized with interactive charts (`Recharts`).
- **Gaia AI Assistant (`/api/gaia`):** Conversational agronomy assistant built on `groq-sdk`, retaining conversation history and user farm context.
- **Authentication & User Settings (`/api/auth`, `/api/user`, `/api/user/[id]`):** User management and custom AI context preferences.
- **Installable PWA:** Offline-ready manifest and mobile-friendly responsive layout.

---

## Running Locally

```bash
git clone https://github.com/VicktzZ/biotech-pwa.git
cd biotech-pwa
pnpm install
npm run dev        # http://localhost:3000
```

Configure Firebase and Groq credentials in `.env.local` before starting the development server.