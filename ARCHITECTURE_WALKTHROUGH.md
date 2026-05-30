# DevFol-io: SaaS Architecture Walkthrough

This document outlines how DevFol-io flows from front to back, covering authentication, database manipulation, and transaction verification.

## 1. Authentication & Single Source of Truth
DevFol-io fundamentally relies on **NextAuth.js** wired directly to **Prisma**.
* When a user visits the stunning unauthenticated landing page (`app/src/app/page.js`), they are prompted to login via the GitHub OAuth Adapter.
* The system securely hits `api/auth/[...nextauth]/route.js`. NextAuth automatically talks to GitHub, grabs the user's name, email, and avatar, and intercepts Prisma to inject this data seamlessly into the database `User` and `Account` tables.
* A user is given `.plan = "FREE"` default schema enforcement.

## 2. Editor & The Dashboard Lifecycle
Instead of multiple bouncing pages, DevFol-io treats the dashboard as a singular, beautiful monolithic application.
* `Sidebar.jsx`: Navigational controls, sign-out operations, and Razorpay triggers.
* `ProfileEditor.jsx`: A high-fidelity form that captures state on fields like Taglines, Bio, Tech Stack, and customizable links.
* `LivePreview.jsx`: A reactive, glass-morphism sandbox. As you type into the editor, React state automatically channels those changes into the Live Preview without needing to hit the database.
* **Saving:** When you hit save, `app/src/app/api/profile/route.js` accepts the PUT request and securely patches the user's row in Neon PostgreSQL via Prisma.

## 3. The Anatomy of the Paywall
A robust SaaS needs an impenetrable paywall. Since client-rendered data cannot be trusted, payments occur synchronously between UI, Razorpay, and the strict Next.js API environment.

1. **The Request:** The user hits "Upgrade to PRO" in the Sidebar. The UI sends a `POST /api/payment/checkout` requesting the "PRO" tier.
2. **The Order Minting:** The server verifies the users `session.user.id`, hardcodes the `amount = 999 * 100`, and natively talks to the `razorpay.orders.create()` API using secret backend keys to mint a traceable `order_id`.
3. **The Pop-Up Execution:** The UI receives this order ID and invokes `<Script src="https://checkout.razorpay.com/v1/checkout.js">`. The user pays.
4. **Verification Hook:** Razorpay returns an encrypted hash payload (`razorpay_signature`). The UI shoots this back to `POST /api/payment/verify`. The backend decodes this using `"sha256"` crypto hashing comparing it against your `RAZORPAY_SECRET`.
5. **The Upgrade:** If authentic, Prisma runs `update({ data: { plan: "PRO" } })`. The system reloads, dropping the banner entirely.

## 4. Automatic Public Routing
Next.js Dynamic Routing turns DevFol-io into a massive network.
* Any request to `yourdomain.com/[username]` routes to `app/src/app/[username]/page.js`.
* It is a Server Component, meaning it talks straight to the Database (bypassing the network layer entirely for speed).
* If a Username maps to our database, the server hydrates a decoupled instance of `LivePreview` strictly statically!

## 5. Deployment Overview
* Set up a Neon.tech Serverless Database.
* Place your Vercel `DATABASE_URL` string in the dashboard.
* Append the `build` script to: `"build": "prisma generate && prisma db push && next build"`.
* Vercel will instantly map `app/` into serverless edge endpoints.
