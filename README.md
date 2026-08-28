# 🩸 LifeLink — AI-Powered Smart Blood Donation & Emergency Response Network

LifeLink connects hospitals with nearby eligible blood donors using **GPS-based matching**, **AI scoring**, and **instant SMS alerts**. When a hospital raises an emergency blood request, every compatible donor inside a **20 km radius** is found by SQL-side Haversine search and alerted via SMS within seconds.

## ✨ Core Features

- 🚨 **Emergency Blood Requests** — hospitals create requests with blood group, units & urgency
- 📍 **GPS Donor Matching (20 km)** — Haversine distance computed **inside PostgreSQL** (single query, indexed lat/lon) for speed
- 💬 **SMS Alert Engine** — every compatible donor in range receives an SMS (recorded in-app; forwards to a real gateway via `SMS_WEBHOOK_URL`)
- 🧠 **AI Match Scoring** — proximity, volunteer status, donation history, rest period, exact-group bonus
- 🤝 **Live Response Loop** — donors accept → units auto-reserve → hospital is notified → request auto-fulfills
- 📦 **Blood Inventory** — per-group stock with expiry tracking
- 📊 **AI Demand Forecasting** — per-blood-group 7-day demand predictions with confidence
- 🏆 **Gamification** — points, Bronze→Platinum levels, live leaderboard
- ⛺ **Blood Camps** — organized community donation events
- 🔐 **Security** — JWT (httpOnly cookies), bcrypt(12) hashing, RBAC on every route, Zod validation, audit logs
- 👤 **4 Dashboards** — Donor, Hospital, Blood Bank, Admin

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, Tailwind CSS 4 |
| Backend | Next.js API Routes (REST) |
| Database | PostgreSQL + Drizzle ORM |
| Auth | JWT + bcryptjs, HTTP-only cookies |
| Validation | Zod |
| Geo | SQL-side Haversine (fast, DB-native) |

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env   # then edit DATABASE_URL / JWT_SECRET

# 3. Create the database schema
npx drizzle-kit push --force

# 4. Seed demo data (admin, donors, hospital, blood bank, inventory, camps)
npx tsx src/scripts/seed.ts

# 5. Run
npm run dev        # development
npm run build && npm start   # production
```

## 👥 Demo Accounts (password: `password123`)

| Role | Email | Notes |
|---|---|---|
| Admin | `admin@lifelink.health` | Full platform control |
| Donor | `alice@test.com` | O+ donor ~1 km from the hospital |
| Donor | `eve@test.com` | O− donor (universal) |
| Hospital | `hospital@test.com` | City General Hospital, SF |
| Blood Bank | `bloodbank@test.com` | Central Blood Bank |

### Try the emergency SMS flow (2 minutes)
1. Login as `hospital@test.com` → **Blood Requests** → create a *critical O+* request
2. Watch `matchedDonors` + `smsSent` — donors within 20 km are alerted instantly
3. Login as `alice@test.com` → **Notifications** shows the SMS with her distance → **Requests** → *Respond 🩸*
4. Back as the hospital → **Notifications** shows "Alice Johnson accepted your request… 1/4 units secured"

## 🔌 API Overview

| Endpoint | Methods | Access | Purpose |
|---|---|---|---|
| `/api/health` | GET | public | Health check |
| `/api/auth/register` | POST | public | Multi-role signup (+ GPS coords) |
| `/api/auth/login` | POST | public | JWT login |
| `/api/auth/logout` | POST | public | Logout |
| `/api/auth/me` | GET | authed | Current user + profile |
| `/api/requests` | GET / POST | authed / hospital+admin | List / create blood requests → **triggers GPS+SMS** |
| `/api/respond` | POST | donor | Accept a request, notify hospital |
| `/api/notifications` | GET / PATCH | authed | Inbox / mark-read |
| `/api/inventory` | GET / POST | authed / staff | Stock levels, expiry |
| `/api/donations` | GET / POST | authed / staff | Record donations (+points) |
| `/api/camps` | GET / POST | authed / admin+hospital | Blood camps |
| `/api/leaderboard` | GET | authed | Top donors |
| `/api/analytics` | GET | authed | Platform stats + AI forecast |
| `/api/admin/users` | GET / PATCH | admin | User management |
| `/api/audit` | GET | admin | Audit trail |

## 📁 Project Structure

```
src/
├── app/
│   ├── (auth)/login, register        # public auth pages (browser GPS capture)
│   ├── dashboard/                    # donor · hospital · blood-bank · admin
│   ├── api/                          # 15 REST endpoints (see table above)
│   └── page.tsx                      # landing page
├── db/
│   ├── schema.ts                     # 14 tables, enums, FKs, indexes
│   └── index.ts                      # pg pool + drizzle client
├── lib/
│   ├── auth.ts                       # JWT + bcrypt helpers
│   ├── api-helpers.ts                # jsonSuccess/jsonError/requireAuth/requireRole
│   ├── notification-engine.ts        # SQL Haversine + SMS dispatch engine
│   └── utils.ts                      # scoring, blood compatibility, levels
└── scripts/seed.ts                   # idempotent demo seed
```

## 🔐 Environment Variables

See [.env.example](.env.example). Required: `DATABASE_URL`, `JWT_SECRET`. Optional: `SMS_WEBHOOK_URL` for a real SMS gateway (fire-and-forget; never blocks the request lifecycle).

---

Built with ❤️ to save lives. MIT License.
