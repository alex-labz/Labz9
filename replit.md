# Labz8 KOL Marketing Platform

## Overview

Full-stack KOL (Key Opinion Leader) marketing platform built as a pnpm workspace monorepo using TypeScript. Manages KOLs, campaigns, applications, chats, analytics, and offer coordination.

**Admin path**: `/dhbesjxbx` (hidden admin dashboard)

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Wouter + TanStack Query + Framer Motion
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **Theme**: Fira Code monospace, dark console-style green/black
- **Auth**: Session-based (SESSION_SECRET env var)

## Structure

```text
workspace/
├── artifacts/
│   ├── api-server/         # Express 5 API (port from PORT env, default 8080)
│   └── web-app/            # React + Vite frontend (port from PORT env)
├── lib/
│   ├── api-client-react/   # React Query hooks (manually maintained, not generated)
│   │   └── src/
│   │       ├── generated/api.ts          # Core CRUD hooks (kols, campaigns, cases, sections, tags, users, posts)
│   │       ├── generated/api.schemas.ts  # TypeScript interfaces
│   │       ├── custom-fetch.ts           # Fetch wrapper with base URL + auth headers
│   │       ├── chat.ts                   # Offer chat hooks
│   │       ├── analytics.ts              # Session analytics hooks
│   │       ├── campaign_chats.ts         # Campaign chat hooks
│   │       ├── project_requests.ts       # Project request + offer settings hooks
│   │       └── submissions.ts            # Campaign submission hooks
│   ├── api-zod/            # Zod schemas (legacy, may be unused)
│   └── db/                 # Drizzle ORM schema + DB connection
│       └── src/schema/
│           ├── users.ts                  # Users (ipAddress, lastSeen, chatStatus, links)
│           ├── kols.ts                   # KOLs
│           ├── campaigns.ts              # Campaigns + campaign_submissions
│           ├── applications.ts           # KOL applications
│           ├── cases.ts                  # Case studies
│           ├── posts.ts                  # News posts
│           ├── project_requests.ts       # Project requests (offer settings fields)
│           ├── sections.ts               # Content sections
│           ├── tags.ts                   # Tags
│           ├── chat.ts                   # Offer chat messages (with @mentions)
│           ├── user_sessions.ts          # IP/analytics session tracking
│           └── campaign_chats.ts         # Campaign-specific chats
├── tsconfig.base.json      # Shared TS options
└── pnpm-workspace.yaml     # Workspace config
```

## Key Features

- **KOL management**: CRUD for KOL profiles with follower counts, niches, social links
- **Campaign system**: Campaigns with custom form fields, tag associations, statuses
- **Applications**: KOL applications with multi-stage approval workflow
- **Offer chats**: Real-time chat between users and admins on project requests, @mention support
- **Campaign chats**: Auto-created chat when KOL application approved, with status management
- **Analytics**: IP tracking, session analytics, platform stats for admin dashboard
- **User profiles**: Bio, links (JSON), EVM wallet, chat status (VIP/Partner/Team/etc.)
- **Offer settings**: Budget, deadline, conditions on project requests
- **Admin dashboard**: Full CRUD + analytics + chat management at hidden route

## API Routes

All routes prefixed with `/api`:

- `GET/POST /api/healthz` — health check
- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`
- `GET/POST /api/kols`, `PUT/DELETE /api/kols/:id`
- `GET/POST /api/campaigns`, `PUT/DELETE /api/campaigns/:id`
- `GET/POST /api/campaigns/:id/submissions`, `PUT /api/submissions/:id/status`
- `GET/POST /api/cases`, `PUT/DELETE /api/cases/:id`
- `GET/POST /api/applications`, `PATCH /api/applications/:id/status`
- `GET/POST /api/sections`, `PUT/DELETE /api/sections/:id`
- `GET/POST /api/tags`, `PUT/DELETE /api/tags/:id`
- `GET/PATCH /api/users/:id`, `PATCH /api/users/:id/rank`, `PATCH /api/users/:id/chat-status`
- `GET/POST /api/posts`, `DELETE /api/posts/:id`
- `GET/POST /api/project-requests`, `PATCH /api/project-requests/:id/status`
- `PATCH /api/project-requests/:id/offer-settings`
- `GET/POST /api/chat/:requestId`, `PATCH /api/chat/:requestId/read`
- `GET/POST /api/campaign-chats`, `PATCH /api/campaign-chats/:id/status`
- `GET/POST /api/campaign-chats/:id/messages`
- `GET /api/analytics/admin`, `POST /api/analytics/session/*`
- `POST /api/upload` — file upload (multer)

## Development

```bash
# Push DB schema
pnpm --filter @workspace/db run push-force

# Build DB types (required before api-server typecheck)
cd lib/db && npx tsc -p tsconfig.json

# Typecheck api-server
pnpm --filter @workspace/api-server run typecheck

# Start services (via workflows)
# API server: artifacts/api-server: API Server
# Web app: artifacts/web-app: web
```

## TypeScript Notes

- `lib/db` must be built (`tsc -p tsconfig.json`) before api-server typecheck since it uses project references
- DB exports `.d.ts` only (no JS emit needed for runtime — esbuild handles bundling)
- All api-client-react hooks are manually maintained (not orval-generated) due to custom endpoint designs
