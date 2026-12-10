# Svelte + Supabase AI Character Chat Starter Kit (BloomingChat)

A mobile-first AI character chat boilerplate built with **Vite + Svelte**, **Supabase**, and **Cloudflare Pages**. Skip repetitive setup for authentication, database RLS policies, and serverless Gemini API proxying—launch your own AI character chat web app right away.

🚀 **Live Demos:** **[Basic Live Sandbox](https://svelte-mobile-app-basic.pages.dev/)** | **[Pro Live Sandbox](https://svelte-mobile-app-pro.pages.dev/)**  
📦 **Get the Code:** **[Get Basic ($19 — Unlimited Projects)](https://blooming507.gumroad.com/l/bloomingchat-basic)** | **[Get Pro (Early Bird Discount)](https://blooming507.gumroad.com/l/bloomingchat)**

---

## ✨ Core Features

Focused strictly on the essential architecture needed to launch a fast, lightweight AI chat service without bloated dependencies:

* **Mobile-First Responsive UI (`480px` Base):** Engineered with smooth touch gestures, Light/Dark mode support, and clean CSS variables (`--bg-main`, `--bg-card`, `--point-blue`) for effortless customization and rebranding.
* **40+ Modular Svelte Components:** Production-ready UI components including social feeds, fullscreen chatrooms, character creation wizards, and notice/store/support overlays.
* **Complete Supabase Auth Pipeline:** Full account management out of the box—email sign-up/login, Google OAuth, password resets, RLS-secured duplicate checks, and cascading account deletion.
* **Serverless Gemini API Proxy & In-App Sandbox:** Backend API proxy built on Cloudflare Pages Functions, plus a floating in-browser developer widget (`DemoApiWindow.svelte`) to test temporary API keys directly in the UI without editing `.env` files.

---

## 📦 Basic vs. Pro Edition & Pricing

| Feature | Basic (Wireframe Edition) | Pro (Full Asset Edition) |
| :--- | :---: | :---: |
| **Pricing & License** | **$19** (Includes **Unlimited** personal & commercial projects) | **Standard (1 Project):** ~~$129~~ → **$79** (`EARLYBIRD50`)<br>**Unlimited (Unlimited Projects):** ~~$249~~ → **$159** (`EARLYBIRD90`) |
| **Core Full-Stack Architecture** (Svelte + Supabase + CF Pages) | ✅ | ✅ |
| **Auth & DB Schema** (`schema.sql`, OAuth, Email Templates) | ✅ | ✅ |
| **40+ Modular UI Components & Light/Dark Mode** | ✅ | ✅ |
| **UI Icons** | 60+ Minimal Wireframe Icons | 100+ Custom-Designed PNG Icons |
| **Original Character Illustrations (20+)** | ❌ (Clean placeholder cards included) | ✅ |

---

## 🚀 Quick Setup Summary (Full Guide Included in `README.md`)

The full source package includes a step-by-step deployment manual. Here is the core workflow:

1. **Local Development & Testing**
   * Run `npm install` followed by `npm run dev` for rapid frontend UI development.
   * To simulate Cloudflare Pages Functions locally, add your keys to `.env` and `.dev.vars`, then run `npm run build` → `npx wrangler pages dev dist`.
2. **Cloudflare Pages Deployment**
   * Connect your GitHub repository, select the **`Svelte`** framework preset (do **not** select SvelteKit), and change the build output directory from `public` to **`dist`**.
   * Register your environment variables (`GEMINI_API_KEY`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`) and deploy.
3. **Supabase Database & Auth Setup**
   * Run the included `supabase/schema.sql` in the SQL Editor to generate all tables and RLS policies in one click.
   * Apply the included HTML auth email templates, configure custom SMTP (Gmail), and add your Redirect URLs and Google OAuth credentials.

---

## 🛠️ Support & Feedback

This is a self-hosted starter kit provided as-is without 1-on-1 debugging or custom feature development. For bug reports, feature suggestions, or licensing questions, please use the channels below:

* **Bug Reports & Feedback:** 👉 **[bloomingchat-issues](https://github.com/heyblooming1700/bloomingchat-issues)**
* **Commercial & General Inquiries:** `hey.blooming1700@gmail.com`
