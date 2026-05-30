# DevFol-io 🚀

**Ship your premium developer portfolio in 10 minutes.**

DevFol-io is a modern SaaS portfolio builder made specifically for developers. Stop wrestling with CSS, database setups, and configuration. Simply connect your GitHub account, choose from several stunning design templates, reorder your projects, and share your live dev card page.

![DevFol-io](https://img.shields.io/badge/Status-Active_Alpha-emerald.svg)
![Next.js](https://img.shields.io/badge/Next.js-16_Turbopack-black.svg)
![Prisma](https://img.shields.io/badge/Prisma-7_Client-blue.svg)
![License](https://img.shields.io/badge/License-MIT-orange.svg)

---

## ✨ Core Features

* **GitHub Repository Sync**: Authenticate with GitHub using NextAuth and fetch all your public repositories dynamically (`POST /api/projects/sync`) into your dashboard.
* **Interactive Project Reordering & Pinning**: Toggle pins to specify which repositories are showcased, and use simple "Move Up" / "Move Down" sorting controls to swap repository display order on the fly.
* **4 Prebuilt Premium Templates**: Change themes dynamically inside the dashboard and watch your public portfolio update instantly:
  1. **Obsidian (Default)**: Dark mode glassmorphism with soft violet ambient glows.
  2. **Minimalist Light**: Clean black-and-white grid, custom fine borders, and refined sans-serif styling.
  3. **Cyberpunk Neon**: High-contrast, dark terminal mode featuring hot pink and neon borders.
  4. **Retro Terminal**: Phosphor green monospace fonts evoking a classic vintage CRT system.
* **Visitor Traffic Analytics**: Logs every page visit dynamically using a robust server-side logger. View daily views counts over the last 7 days plotted on a custom, responsive dashboard bar chart.
* **Direct Messaging Inbox**: A direct form on your public portfolio page lets recruiters and other developers send inquiries directly to your database, which populate instantly in your dashboard inbox tab.
* **Razorpay Payment Tiers**: Core billing structures prebuilt into panels to facilitate Free, Pro, and Lifetime account upgrades.

---

## 🛠 Tech Stack

* **Frontend & Backend APIs**: Next.js 16 (App Router, Turbopack Compiler)
* **ORM & Database**: Prisma 7 (using a SQL-driver adapter pattern)
* **Local Database**: SQLite (`dev.db`)
* **Production Database**: Neon PostgreSQL
* **Authentication**: NextAuth.js (GitHub Provider with automated handle extraction)
* **Payments**: Razorpay Gateway Integration

---

## 🚀 Local Setup Workflow

### 1. Clone the Workspace
```bash
git clone https://github.com/yourusername/devfolio.git
cd devfolio/app
```

### 2. Install Dependencies
Install all modules, including the Prisma 7 client engine, the SQLite adapter, and native sqlite drivers:
```bash
npm install
```

### 3. Setup Environment Variables
Create a `.env` file in the `/app` directory:
```env
# Local SQLite Database
DATABASE_URL="file:./dev.db"

# GitHub OAuth App Configuration
GITHUB_ID="your_github_client_id"
GITHUB_SECRET="your_github_client_secret"

# NextAuth Configuration
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate_a_random_32_char_secret_string"

# Razorpay Integration
RAZORPAY_KEY_ID="rzp_test_xxxxxx"
RAZORPAY_SECRET="your_razorpay_secret"
NEXT_PUBLIC_RAZORPAY_KEY="rzp_test_xxxxxx"
```

### 4. Push Database Schema
Migrate and push the database models (`User`, `Project`, `VisitorLog`, `Message`) to your local SQLite file, and compile client definitions:
```bash
npx prisma generate
npx prisma db push
```

### 5. Launch the App
Start the development server:
```bash
npm run dev
```
*Visit `http://localhost:3000` to view the dashboard!*

---

## 📊 Database Schema Details

The local schema is configured within `app/prisma/schema.prisma`. It tracks:
* **User**: Handles tech stacks, social profiles, chosen template (`default`, `minimalist`, `neon`, `retro`), and subscription levels.
* **Project**: Tracks repository metadata, language badges, stars, pins, and custom order arrays.
* **VisitorLog**: Keeps track of timestamped traffic counts for page visits.
* **Message**: Stores text messages sent from the public visitor contact widget.

---

## 🔌 Prisma 7 Driver Adapter Notice
Prisma 7 has decoupled native database engines from the core client. To ensure compilation stability during builds and edge execution, local SQLite usage is configured with `@prisma/adapter-better-sqlite3` and `better-sqlite3`. In production, this can be seamlessly configured to connect to PostgreSQL/Neon using `@prisma/adapter-pg`.

---
*Built with ❤️ for Developers.*
