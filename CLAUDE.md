# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# EventHub - Project Conventions for Claude Code

## Project Overview
EventHub is a full-stack event ticket booking platform built for QA training. Users can browse events, book tickets, manage bookings, and create events. Each user operates in an isolated sandbox — events and bookings created by one user are not visible to others.

## Tech Stack
- **Frontend**: Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, React Query v5
- **Backend**: Express.js, Prisma ORM, MySQL 8+
- **Auth**: JWT (7-day expiry), bcryptjs
- **Testing**: Playwright E2E (Chromium only), targeting the deployed site

## Project Structure
```
eventhub/
├── frontend/          # Next.js 14 app (port 3000)
│   ├── app/           # Pages (App Router): /, /events, /events/[id], /bookings, /bookings/[id], /admin/events, /admin/bookings, /login, /register
│   ├── components/    # React components (ui/, events/, bookings/, layout/)
│   ├── lib/           # API clients (axios), hooks (React Query), providers
│   └── types/         # TypeScript interfaces
├── backend/           # Express API (port 3001)
│   ├── app.js         # Express setup (CORS, routes, Swagger)
│   ├── server.js      # HTTP server, DB connect
│   └── src/
│       ├── routes/        # Express routers with Swagger JSDoc
│       ├── controllers/   # Thin HTTP layer (calls services)
│       ├── services/      # Business logic + FIFO pruning
│       ├── repositories/  # Pure Prisma data access
│       ├── validators/    # express-validator middleware
│       ├── middleware/    # authMiddleware, errorHandler, requestLogger
│       ├── utils/errors.js  # NotFoundError, InsufficientSeatsError, ValidationError, ForbiddenError
│       └── config/        # database.js (Prisma singleton), env.js, swagger.js
└── backend/prisma/    # schema.prisma + seed.js (3 static events, 2 test users)
```

## Architecture Pattern
Backend follows layered architecture: Routes → Controllers → Services → Repositories → Database

All protected routes require `Authorization: Bearer <token>` header. The auth middleware attaches `req.user = { userId, email }`.

## Commands to Run
```bash
npm run setup        # Install deps in /backend and /frontend (first-time setup)
npm run dev          # Start frontend + backend concurrently
npm run seed         # Upsert 3 static events + 2 test users; clear all dynamic events/bookings
npm run db:push      # Push Prisma schema to DB (non-interactive, no migration files)
npm run migrate      # Run prisma migrate dev (interactive, creates migration files)
npm run test         # Run all Playwright tests
npm run test:ui      # Playwright with UI mode
npx playwright test tests/<file>.spec.js --reporter=line  # Run single test
```

Swagger UI: `http://localhost:3001/api/docs`

## API Endpoints

All routes are prefixed `/api`.

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | — | Register; returns JWT + user |
| POST | `/auth/login` | — | Login; returns JWT + user |
| GET | `/auth/me` | ✓ | Validate token |
| GET | `/events` | ✓ | List events (paginated; `category`, `city`, `search`, `page`, `limit`) |
| GET | `/events/:id` | ✓ | Single event |
| POST | `/events` | ✓ | Create event |
| PUT | `/events/:id` | ✓ | Update event (owner only, non-static only) |
| DELETE | `/events/:id` | ✓ | Delete event (owner only, non-static only) |
| GET | `/bookings` | ✓ | List bookings (paginated, `status` filter) |
| GET | `/bookings/:id` | ✓ | Booking detail |
| GET | `/bookings/ref/:ref` | ✓ | Lookup by booking ref |
| POST | `/bookings` | ✓ | Create booking |
| DELETE | `/bookings/:id` | ✓ | Cancel booking |
| DELETE | `/bookings` | ✓ | Clear all bookings for user |

## Key Business Rules
- **User isolation**: `availableSeats` on each event is computed per-user — the raw DB column minus that user's active bookings for that event. Static events appear to all users with their full seat count.
- **Static events**: Seeded with `isStatic: true`. Visible to all users but cannot be modified or deleted. Available seats never decrement.
- **Max 6 user-created events**: On overflow, the oldest dynamic event (and its bookings) is deleted (FIFO).
- **Max 9 bookings per user**: On overflow, the oldest booking (preferring a different event) is deleted (FIFO).
- **Booking ref format**: `<EVENT_TITLE[0].toUpperCase()>-<6 alphanumeric chars>` (e.g. `W-A3B2C1` for "World Tech Summit"). The `EVT-` prefix in API docs is illustrative only.
- **Seat count**: Decrements on booking; restores on cancellation. For dynamic events this is computed on read, not stored separately.
- **Refund eligibility**: quantity = 1 → eligible; quantity > 1 → not eligible. This is purely client-side logic.
- **Cross-user booking access**: Returns 403 ForbiddenError ("You are not authorized to view this booking").
- **Cascade delete**: Deleting an event cascades to its bookings.

## Testing Conventions
- Tests target the **deployed** site: `https://eventhub.rahulshettyacademy.com` (configured as `baseURL` in `playwright.config.ts`)
- Test files go in `tests/` as `<feature-name>.spec.js`
- Follow guidelines in `.claude/docs/playwright-best-practices.md`
- Locator priority: `data-testid` > role > label/placeholder > ID > CSS class
- No `page.waitForTimeout()` — use `expect().toBeVisible()`
- Tests must be self-contained (login → clear state → action → assert)
- Primary test account: `rahulshetty1@gmail.com` / `Magiclife1!`
- Secondary test account (cross-user tests): `rahulshetty1@yahoo.com` / `Magiclife1!`

## Key `data-testid` Selectors
| `data-testid` | Element |
|---|---|
| `event-card` | Each event card in listings |
| `book-now-btn` | "Book Now" link on event card |
| `confirm-booking-btn` | Submit booking button |
| `booking-ref` | Booking reference on confirmation card |
| `booking-card` | Each booking card in my bookings list |
| `cancel-booking-btn` | Cancel booking button |
| `confirm-dialog-yes` | Confirm button in any confirmation dialog |
| `admin-event-form` | Admin event create/edit form |
| `event-table-row` | Each row in admin events table |
| `edit-event-btn` / `delete-event-btn` | Action buttons in admin table row |
| `nav-events` / `nav-bookings` | Navbar links |

## Custom Slash Commands (Agents)
- `/generate-tests <feature>` — AI Test Automation Engineer: generates Playwright tests
- `/review-tests <file>` — AI Code Reviewer: reviews test code quality
- `/create-scenarios <area>` — AI Functional Tester: creates test scenario documents
- `/test-strategy <scenarios>` — AI Test Architect: assigns tests to optimal pyramid layers

## Skill Documents
- `.claude/docs/playwright-best-practices.md` — Playwright testing standards
- `.claude/docs/eventhub-domain.md` — Domain knowledge and business rules

## Code Style
- Backend: JavaScript with JSDoc, Express patterns
- Frontend: TypeScript, React hooks, Tailwind utility classes
- Tests: JavaScript with Playwright test runner
