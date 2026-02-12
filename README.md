# 🔖 Smart Bookmark App

A simple real-time bookmark manager built with **Next.js (App Router)** and **Supabase**.  
Users can sign in using Google, save personal bookmarks, and see updates instantly across tabs.

---

## ✨ Features

- 🔐 Google OAuth Login (No email/password)
- ➕ Add bookmarks (URL + Title)
- 🔒 Bookmarks are private per user
- ⚡ Realtime sync across tabs (no refresh)
- ❌ Delete own bookmarks
- ☁️ Deployed on Vercel

---

## 🛠 Tech Stack

- Frontend: Next.js (App Router), React
- Backend: Supabase (Auth, Database, Realtime)
- Database: PostgreSQL (Supabase)
- Styling: Tailwind CSS
- Deployment: Vercel

---

## ⚙️ Setup Instructions

### Clone Repo

\`\`\`bash
git clone https://github.com/imtushrpwar/smart-bookmark.git
cd smart-bookmark
npm install
\`\`\`

---

### Environment Variables

Create .env.local

\`\`\`env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
\`\`\`

---

### Run Locally

\`\`\`bash
npm run dev
\`\`\`

---


## Problems Faced & Solutions

**Google OAuth redirect loop**  
- Cause: Session cookie was not persisted after OAuth login  
- Fix: Implemented createServerClient in /auth/callback to correctly store session cookies  

**/auth/callback returned 404**  
- Cause: Incorrect file name (routes.js instead of route.js) in Next.js App Router  
- Fix: Renamed file to route.js inside app/auth/callback/  

**Invalid Supabase URL error**  
- Cause: Environment variables were not loaded properly  
- Fix: Corrected .env.local and restarted development server  

**Next.js layout runtime error**  
- Cause: Missing required html and body tags in root layout  
- Fix: Implemented proper app/layout.js structure  

**RLS blocking data access**  
- Cause: Missing Row Level Security policies in Supabase  
- Fix: Added secure policies so users can access only their own bookmarks   

---

## 👨‍💻 Author

Tushar Pawar

---
