# GITA Decision Log

Each entry records a decision, the reason for it, and its status. Entries are never deleted. A changed decision gets a new entry that refers to the old one.

## D-001: Use Supabase as the database and authentication provider
- **Date:** 2026-12-07
- **Status:** Accepted (named in the brief)
- **Reason:** The brief specifies Supabase. It combines PostgreSQL, authentication, file storage and Row Level Security in one service.
- **Note:** I first suggested Neon for the database. Supabase replaces that suggestion, because the brief requires it.

## D-002: Use Next.js with the App Router and TypeScript
- **Date:** 2026-12-07
- **Status:** Accepted (named in the brief)
- **Reason:** Next.js is the framework Vercel supports most directly. It handles pages, server logic and deployment in one project.

## D-003: Deploy to Vercel from GitHub
- **Date:** 2026-12-07
- **Status:** Accepted (named in the brief)
- **Reason:** Every push to a branch creates a preview link for testing. Only merges to `main` reach the live site.

## D-004: Plain SQL migrations through the Supabase CLI, no extra ORM
- **Date:** 2026-12-07
- **Status:** **Pending owner decision**
- **Options:**
  - *Option A (recommended):* Supabase CLI with numbered SQL files. Fewer dependencies, and you learn the real database language.
  - *Option B:* Prisma or Drizzle. Friendlier type-safe code, but one more layer to learn and maintain.
- **Recommendation:** Option A, since the brief asks for a learner-friendly, maintainable system and warns against unnecessary dependencies.

## D-005: Google Drive video access through a server-side service account
- **Date:** 2026-12-07
- **Status:** **Pending owner decision**
- **Options:**
  - *Option A (recommended):* A Google service account. The server checks enrolment, then streams or issues a short-lived access link. Students never see Drive links or credentials.
  - *Option B:* Share each Drive file with each student. Simple to describe, but it does not scale, is hard to revoke, and runs into Drive quota limits.
- **Limitation to accept:** Drive is not a protected streaming service. A determined viewer may still capture a video they can play. Migration to Mux or Cloudflare Stream is recommended when revenue justifies it.

## D-006: Repository and account ownership
- **Date:** 2026-12-07
- **Status:** **Pending owner decision**
- **Question:** Should the GitHub repository sit under a personal account or a GITA organisation? Which name should it have?
- **Constraint from the brief:** The owner must keep administrative control of GitHub, Vercel, Supabase, Google Cloud, Google Drive, Paystack, the domain, email and video hosting.

## D-007: Institutional details are placeholders
- **Date:** 2026-12-07
- **Status:** Accepted
- **Reason:** The brief forbids inventing accreditations, partnerships, testimonials, instructor credentials or statistics. Any unconfirmed detail will be marked as an editable placeholder until the owner confirms it.

## D-008: Proposed colour values for the brand palette
- **Date:** 2026-12-07
- **Status:** **Pending owner decision**
- **Reason:** The brief names the colours (Deep Navy, Royal Blue, Elegant Gold) but gives no codes. Proposed values: Navy `#0B1F4B`, Royal Blue `#1F4FD1`, Gold `#C9A227`, neutral grey `#F3F4F6`.
- **Constraint:** Gold is used only for decoration and for text on navy, because gold on white fails contrast (about 2.4 : 1).
- **Action needed:** Owner confirms the values or sends the official brand codes.
