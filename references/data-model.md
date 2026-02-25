# Data Model — nini-garden

## Overview

nini-garden is a weekly study/productivity tracker. Each week is represented as a **plant** that grows through sprite stages as the user logs timed sessions. The data layer lives in Supabase (PostgreSQL).

## Tables

### `plants`

One row per week. A plant is created when the user starts tracking a new week.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | PK, auto-generated | Unique identifier |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, default `now()` | When the plant was created |
| `week_start` | `DATE` | NOT NULL, UNIQUE | The Monday this plant represents |
| `plant_type` | `TEXT` | NOT NULL, default `'default'` | Identifies which progression config to use |
| `sprites` | `JSONB` | NOT NULL, default `'[]'` | Ordered array of sprite URLs for this plant |
| `sprite_stage` | `INTEGER` | NOT NULL, default `0` | Current index into the `sprites` array |

### `logs`

Individual timed sessions. A log belongs to exactly one plant.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | PK, auto-generated | Unique identifier |
| `plant_id` | `UUID` | NOT NULL, FK → `plants.id`, ON DELETE CASCADE | The plant (week) this log belongs to |
| `start_tz` | `TIMESTAMPTZ` | NOT NULL, default `now()` | When the timer started |
| `end_tz` | `TIMESTAMPTZ` | Nullable | When the timer stopped; NULL means in-progress |
| `notes` | `TEXT` | Nullable | Optional text the user attaches to the session |

### Indexes

- `idx_logs_plant_start` on `(plant_id, start_tz)` — supports ordering logs chronologically within a plant and general plant-scoped queries.

### Row-Level Security

RLS is enabled on both tables with fully permissive policies (single-user app, no auth). Access is controlled via the Supabase anon/service key stored in Vercel environment variables.

## Week Model

- A week runs **Monday through Sunday**.
- `week_start` stores the Monday as a `DATE`. Computed in PostgreSQL with `date_trunc('week', now())::date` or on the client with `date-fns`:
  ```ts
  import { startOfWeek } from 'date-fns';
  const monday = startOfWeek(new Date(), { weekStartsOn: 1 });
  ```
- The `UNIQUE` constraint on `week_start` prevents duplicate plants for the same week.
- A plant does **not** need to be created on Monday. If the user starts on Tuesday, that week can only accumulate 5 logged days instead of 6. The schema doesn't enforce this — it's just a natural consequence.

## Sprite Progression

Sprite advancement is **app-side logic**, not stored in the database. The DB only tracks the current `sprite_stage` (an index into the `sprites` array).

Progression thresholds are defined per `plant_type` in a config file:

```ts
// Example: lib/plant-configs.ts
const PLANT_CONFIGS = {
  default:   { thresholds: [1, 2, 3, 4, 5, 6] },
  rose:      { thresholds: [1, 2, 4, 6] },
};
```

Each threshold value is the number of **distinct days with at least one completed log** required to reach that sprite stage. The app counts distinct days, looks up the config, determines the correct stage, and updates `sprite_stage` if it changed.

This keeps the DB focused on state while the game logic stays in code where it's easy to iterate on.

## Edge Cases

### Timer spans midnight

If a user starts a timer before midnight and hasn't stopped it by 00:00, the app pins `end_tz` to **23:59:59** of the day the timer was started. The rationale: the log counts toward the day it was started, not the next day. Any time after midnight is silently dropped.

**App logic (pseudocode):**
```
if end_tz is on a different date than start_tz:
    end_tz = start_tz.date at 23:59:59 in user's timezone
```

### Timer never stopped (open log)

If `end_tz IS NULL`, the timer is considered in-progress. On the next app load:

1. If it's still the same calendar day as `start_tz` → the session is still "running," show the active timer.
2. If it's a new day → the session exceeded midnight. Pin `end_tz` to 23:59:59 of the start day (same rule as above).

### Missing a day

If the user doesn't log on a particular day, the plant simply doesn't advance a sprite stage for that day. Missing one day means the final sprite stage is unreachable for that week.

### Multiple logs per day

Allowed and expected. A user might study in the morning and evening. Each is a separate log row. For sprite progression, only the **count of distinct days** matters, not the number of individual logs.

## Supabase API Setup

### Dependencies

Install the Supabase JS client:

```bash
bun add @supabase/supabase-js
```

`@supabase/ssr` is not needed since we have no auth/session management.

### Environment Variables

Already provisioned in `.env` and Vercel:

| Variable | Scope | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Client + Server | Supabase project URL |
| `SUPABASE_SECRET_KEY` | Server only | Service role key — bypasses RLS, **never expose to the browser** |

### Supabase Client (`lib/supabase.ts`)

A single server-side client using the service role key. All DB access happens through Next.js Route Handlers (server-side), so we don't need a browser client.

```ts
import { createClient } from '@supabase/supabase-js';

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SECRET_KEY!
);
```

This client is used exclusively in Route Handlers (`app/api/...`). The service role key bypasses RLS, which is fine for a single-user app. If auth is added later, switch to per-request clients with the anon key + user JWT.

### API Routes

All routes live under `app/api/` using Next.js App Router [Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers). The frontend calls these endpoints; the frontend never talks to Supabase directly.

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/plants` | List all plants (ordered by `week_start` desc) |
| `GET` | `/api/plants/[id]` | Get a specific plant with its logs |
| `POST` | `/api/plants` | Create a plant for the current week |
| `POST` | `/api/plants/[id]/start-timer` | Start a new log (timer) for a plant |
| `PATCH` | `/api/plants/[id]/stop-timer` | Stop the active log — sets `end_tz`, applies midnight clamping |
| `PATCH` | `/api/plants/[id]` | Update a plant (e.g., advance `sprite_stage`) |

#### File structure

```
app/api/
├── plants/
│   ├── route.ts              # GET (list) + POST (create)
│   └── [id]/
│       ├── route.ts          # GET (detail) + PATCH (update)
│       ├── start-timer/
│       │   └── route.ts      # POST
│       └── stop-timer/
│           └── route.ts      # PATCH
```

#### Route behavior notes

**`GET /api/plants`** — Returns all plants ordered by `week_start` descending. Each plant includes a count of distinct logged days (for the frontend to show progression). Optionally include the logs inline or let the detail endpoint handle that.

**`POST /api/plants`** — Computes `week_start` as the Monday of the current week. If a plant already exists for that week (unique constraint violation), return the existing one instead of erroring. Accepts `plant_type` and `sprites` in the request body.

**`GET /api/plants/[id]`** — Returns the plant and all its logs ordered by `start_tz` descending. Also returns the count of distinct logged days for sprite progression.

**`POST /api/plants/[id]/start-timer`** — Creates a new log with `start_tz = now()` and `end_tz = NULL`. Before creating, check for any existing open log (`end_tz IS NULL`) on this plant — if one exists, close it first (apply midnight clamping if needed) before starting a new one.

**`PATCH /api/plants/[id]/stop-timer`** — Finds the open log (`end_tz IS NULL`) for this plant and sets `end_tz`. Applies midnight clamping: if `now()` is on a different calendar day than `start_tz`, pin `end_tz` to `23:59:59` of the start day. After stopping, recompute and update `sprite_stage` based on distinct logged days.

**`PATCH /api/plants/[id]`** — General update for plant fields (e.g., manually correcting `sprite_stage`, updating `sprites` array).

#### Querying distinct logged days

Used by multiple routes for sprite progression. The query:

```sql
SELECT COUNT(DISTINCT start_tz::date)
FROM logs
WHERE plant_id = $1 AND end_tz IS NOT NULL;
```

Only completed logs (non-null `end_tz`) count toward progression. Via the Supabase client, this is easiest as an RPC or computed inline — there's no native `COUNT(DISTINCT expression)` in the query builder, so use `.rpc()` with a small SQL function or just fetch the logs and count client-side (trivial at this scale).

## SQL Migration

The full migration that was run in the Supabase SQL Editor:

```sql
CREATE TABLE plants (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  week_start   DATE NOT NULL UNIQUE,
  plant_type   TEXT NOT NULL DEFAULT 'default',
  sprites      JSONB NOT NULL DEFAULT '[]'::jsonb,
  sprite_stage INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE logs (
  id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  plant_id  UUID NOT NULL REFERENCES plants(id) ON DELETE CASCADE,
  start_tz  TIMESTAMPTZ NOT NULL DEFAULT now(),
  end_tz    TIMESTAMPTZ,
  notes     TEXT
);

CREATE INDEX idx_logs_plant_start ON logs (plant_id, start_tz);

ALTER TABLE plants ENABLE ROW LEVEL SECURITY;
ALTER TABLE logs ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow all on plants" ON plants
  FOR ALL USING (true) WITH CHECK (true);

CREATE POLICY "Allow all on logs" ON logs
  FOR ALL USING (true) WITH CHECK (true);
```
