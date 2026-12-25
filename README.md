# Fieldnote

> *A simpler way to book time with your business.*

Fieldnote is a responsive appointment-scheduling MVP for independent local service businesses, seeded with **Alder & Comb** (a demo neighborhood hair studio in Portland, Oregon).

## Tech stack

The repository started empty, so this MVP uses a maintainable, standard web stack:

- **React 19 + TypeScript + Vite**
- **React Router** for customer and owner routes
- **Lucide React** for restrained UI icons
- **CSS Custom Properties** (`src/styles/index.css`) implementing a warm editorial design system (deep ink, warm paper off-white, muted stone, botanical pine accent)
- **Vitest + React Testing Library** for domain, repository, and end-to-end flow tests

## Local setup & commands

```bash
npm install
npm run dev        # Start local dev server (default: http://localhost:5173)
npm run typecheck  # TypeScript check
npm test           # Run unit + integration tests
npm run build      # Typecheck + production build into dist/
npm run preview    # Preview production build locally
```

## Routes & entry points

| Route | Purpose |
| --- | --- |
| `/` | Public booking page for Alder & Comb (guided 4-step flow + confirmation + `.ics` export) |
| `/booking/manage` | Customer booking lookup, reschedule, and cancel flow (by reference code + email) |
| `/owner/login` | Demo owner sign-in page |
| `/owner` | Owner dashboard (upcoming/today/needs confirmation/cancelled views, search, detail drawer, confirm/complete/reschedule/cancel actions) |
| `/owner/services` | Create, edit, and activate/deactivate services |
| `/owner/availability` | Weekly working hours, closed dates, business time zone, slot interval, live availability preview, and demo data reset |

## Seeded demo access

- **Owner login email:** `owner@alderandcomb.demo`
- **Owner login password:** `fieldnote-demo`
- **Example customer lookup (`/booking/manage`):** reference `FN-2041`, email `maya.patel@example.com`

All demo appointments are seeded relative to the current local date in the studio's time zone (`America/Los_Angeles`) so upcoming slots are always fresh.

## Architecture & key boundaries

- **`src/domain/`** — Pure, testable logic with zero UI dependencies:
  - `types.ts` — Core models and weekday/timezone definitions
  - `timezone.ts` — DST-safe `Intl.DateTimeFormat` conversions
  - `availability.ts` — Slot calculation respecting weekly hours, closures, service duration (never runs past closing), configurable slot interval (`15`/`30`/`60` min, default `30`), minimum lead time (`60` min), and overlapping bookings
  - `validation.ts` — Field-level validation for bookings, services, weekly hours, and closures
  - `formatting.ts` — Consistent currency (stored as integer cents), duration, date/time, and `.ics` calendar formatting
- **`src/services/`** — Persistence and integration boundaries:
  - `storage.ts` — `FieldnoteRepository` backed by `localStorage` (`fieldnote.demo.db.v1`) with cross-tab `storage` event sync and conflict checks on create/reschedule
  - `notifications.ts` — Documented notification delivery boundary (`local_unconfigured`). No email/SMS provider credentials are configured, so events are logged transparently in-app with status `not_configured` without claiming messages were sent.
  - `auth.ts` — Client-side demo session auth stored in `sessionStorage`
  - `seedData.ts` — Clearly marked Alder & Comb demo dataset

## External integrations & limitations

- **Persistence is browser-local (`localStorage`).** This MVP is not backed by a shared server database, so bookings persist across refreshes in the same browser/origin rather than across devices.
- **Demo owner authentication is client-side only** and must be replaced with real server-side auth before production use.
- **Email/SMS delivery is not configured.** Connect a provider (e.g., Resend, Postmark, or Twilio) inside `src/services/notifications.ts` and a server endpoint before claiming external confirmations are delivered.
- **Payments are out of scope.** Prices are displayed clearly as due in person at the studio.
# Fieldnote
