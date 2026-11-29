# Hi, I'm Eymen 👋

**Computer Systems student at [Riga Technical University](https://www.rtu.lv/en)** · full-stack developer · heading toward **cybersecurity**

📍 Riga, Latvia · 💼 Open to part-time internships in Riga

---

## What I've built

My main projects are live products, so their source code is private. Here's what they do and how they're built. I'm happy to walk through the code in an interview.

### ⏱️ [CronSpark](https://cronspark.com): cron job & uptime monitoring SaaS
Calls developers' HTTP endpoints on a schedule, with execution logs, uptime monitors, public status pages and failure alerts.

- **Security:** SSRF protection that checks every request *and every redirect hop* against private, loopback, link-local / cloud-metadata and IPv4-mapped IPv6 ranges. Connections are pinned to the checked IP so DNS rebinding can't get through.
- **Infrastructure:** web app, BullMQ workers, PostgreSQL, Redis and nginx with Let's Encrypt TLS, all on a self-managed Ubuntu VPS with Docker Compose.
- **Developer experience:** versioned REST API with API keys and a CLI published on npm ([`cronspark-cli`](https://www.npmjs.com/package/cronspark-cli)).

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Docker` `nginx` `Stripe` `Clerk`

### 🧩 [Reduct: Task Paralysis](https://apps.apple.com/app/id6806657448) (iOS, on the App Store)
Breaks a task you keep putting off into tiny physical steps on a visual map. I wrote the whole codebase. My teammate led product ideas and testing.

- **Server-side LLM proxy** (Supabase Edge Function): keeps API keys off the device, checks subscription status and screens crisis-related input before anything is generated.
- **Database:** 23 migrations with row-level security policies, plus full account and data deletion.
- **Subscriptions** with RevenueCat.

`React Native` `Expo` `TypeScript` `Supabase` `PostgreSQL` `LLM API` `RevenueCat`

### 🍽️ CronSpark Menu: multi-tenant QR menu platform
Each business gets its own subdomain and manages its menu from an admin panel. Custom JWT sessions, bcrypt-hashed passwords, a super-admin panel and 38 menu languages.

`Next.js` `TypeScript` `Prisma` `JWT`

---

## Tech I use

**Languages:** TypeScript · JavaScript · SQL · Python
**Web & mobile:** Next.js · React · React Native (Expo) · Node.js · Tailwind CSS
**Back end & infra:** PostgreSQL · Prisma · Redis · Supabase · Docker · nginx · Linux
**Workflow:** Git · AI-assisted development (Claude Code)

## Right now

- 🎓 First year of Computer Systems at RTU
- 🔐 Learning cybersecurity fundamentals: networking, Linux and web application security

## Contact

Best way to reach me: [LinkedIn](https://www.linkedin.com/in/eymen-demirol-820270296/)

*The public repositories below are earlier learning projects from when I started programming.*
