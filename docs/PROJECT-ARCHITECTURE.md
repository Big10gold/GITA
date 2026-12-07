# GITA Architecture (Proposed, for Phase 00 Approval)

## The big picture

GITA is a website with a private learning area, a shop for courses, and back-office tools for staff. Four kinds of visitor use it: the public, students, instructors and administrators.

Think of it as a building with a reception desk, classrooms, staff offices and a record room:

| Part of the building | In the software | Technology |
|---|---|---|
| Reception and public corridors | Public website (home, courses, contact) | Next.js, React, Tailwind |
| Classrooms and student lounge | Student learning area and dashboard | Next.js with protected routes |
| Staff offices | Instructor and admin dashboards | Next.js with role checks |
| Record room | Database (courses, students, payments) | Supabase (PostgreSQL) |
| Security guard | Login and identity checks | Supabase Auth |
| Locks on each filing cabinet | Row Level Security rules | PostgreSQL policies in Supabase |
| Cashier who calls the bank to confirm payment | Payment verification | Paystack API, called from the server |
| Post office | Outgoing email | Resend |
| Storeroom for recorded lessons | Video files | Google Drive, accessed only by the server |

## Layers

1. **Frontend (what the browser shows).** React components built with Next.js. Components are reusable building blocks, like bricks.
2. **Server code (what runs on Vercel).** Next.js server components, route handlers and server actions. This is where rules are enforced: permissions, payment checks, video access.
3. **Database (Supabase PostgreSQL).** Tables with foreign keys (links between records), constraints (rules such as "price cannot be negative") and RLS policies (per-row permissions).
4. **External services.** Paystack, Resend, Google Drive, and later Zoom or Google Meet links.

## Rules that never bend

- The browser is never trusted. Every permission and payment check happens on the server or in the database.
- A payment grants access only after the server confirms it with Paystack, never because the browser says it succeeded.
- Secrets live in environment variables on Vercel and in local `.env` files that are never committed.
- Each feature lives in its own folder so that it can be changed without disturbing others.

## Proposed folder structure

```
gita/
├── docs/                  Project documents and phase reports
│   └── phases/            One completion report per phase
├── src/                   Application code (from Phase 02 onward)
├── supabase/
│   └── migrations/        Database change scripts, applied in order (from Phase 04)
├── .env.example           Template listing required variables, with no values (from Phase 04)
└── README.md
```

Feature folders inside `src/` will be introduced in the phase that needs them.

## Technology choices (proposed)

| Area | Choice | Why |
|---|---|---|
| Framework | Next.js (App Router) | Builds the site and its server logic in one project, and deploys natively to Vercel |
| Language | TypeScript | Catches mistakes before the code runs |
| Styling | Tailwind CSS with shadcn/ui | Consistent design with ready-made, accessible components |
| Database and login | Supabase | PostgreSQL, authentication, storage and RLS in one service, as the brief specifies |
| Database changes | Supabase CLI with plain SQL migrations | Each change is a numbered file that can be reviewed and reapplied. No extra ORM, which keeps dependencies low. (Pending owner confirmation.) |
| Hosting | Vercel | Deploys automatically from GitHub, with preview links for each branch |
| Source control | GitHub | Full history, branches and tags |

Full decision reasoning is in [DECISION-LOG.md](DECISION-LOG.md).
