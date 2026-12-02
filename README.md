# KanpurGym

**A gym management app for local gyms. Each gym gets its own branded app from one shared codebase.**
Live at **[kanpurgym.com](https://kanpurgym.com)** · Built solo by [Aditya Raj (Hex)](https://github.com/INFO-ADI)

> The source code is private because KanpurGym is a paid product. This repo shows what it does and how it's built. Code walkthroughs are available on request: aditya@hexsoftwares.com

![KanpurGym landing page](screenshots/landing.png)

## What it does

Most gyms still chase renewals by phone. KanpurGym gets members to renew on time:

- **WhatsApp reminders**: one tap reminds every member whose fees are due soon
- **Direct UPI payments**: money goes straight to the owner, no commission
- **Owner dashboard**: this month's collection, who's due, who stopped coming, profit after rent and salaries
- **Member app**: days left, workout of the day, diet plan
- **QR attendance, PT packages, supplement shop stock**
- **Works on any phone**: installable web app (PWA), nothing to download from a store

| Owner dashboard | WhatsApp reminders | Member app |
|---|---|---|
| ![Owner dashboard](screenshots/owner-dashboard.png) | ![WhatsApp reminders](screenshots/whatsapp-reminders.png) | ![Member app](screenshots/member-app.png) |

## How it's built

- **Multi-tenant SaaS**: one website and one database. Every gym gets its own app at `<gym>.kanpurgym.com`, with its own name, logo and colours.
- **Data kept apart per gym**: every table is scoped by gym, with Postgres row level security, so a gym can only ever read its own rows.
- **Stack**: PHP 8 router and vanilla JS on Hostinger, Supabase (Postgres, Auth, Edge Functions), Razorpay subscriptions
- **Super admin panel**: creates a gym app in about 2 minutes, handles free trials, subscriptions and demo leads
- **CI/CD**: GitHub Actions deploys on every push to `main`

## Want something like this?

I build Android apps and web apps for small businesses and solo founders.
📧 aditya@hexsoftwares.com · 🌐 [kanpurgym.com](https://kanpurgym.com)
