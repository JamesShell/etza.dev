# CRM data structure

A small CRM for one person, built on Supabase. Each person is a **contact**,
each possible job is a **deal**, and estimates, bookings, messages and notes
are all records attached to the deal.

```
contacts ──< deals ──< estimates
    │          ├──< bookings
    │          ├──< messages   (existing table, linked in)
    └──────────┴──< activities (timeline of everything)
```

## Tables

| Table        | One row per                 | Written by                       |
| ------------ | --------------------------- | -------------------------------- |
| `contacts`   | person (unique email)       | estimate, contact form, Cal hook |
| `deals`      | possible job                | estimate, contact form, admin    |
| `estimates`  | pricing builder submission  | `/api/contact` (estimate)        |
| `bookings`   | Cal.com booking             | Cal.com webhook                  |
| `messages`   | contact form message        | `/api/contact` (contact)         |
| `activities` | event on the timeline       | every write above, plus admin    |

## Schema

```sql
create extension if not exists citext;

-- One row per person, matched on email.
create table public.contacts (
    id            uuid primary key default gen_random_uuid(),
    created_at    timestamptz not null default now(),
    email         citext not null unique,
    name          text,
    company       text,
    location      text,
    -- First touch: where they came from the first time. Never overwritten.
    source        text not null,              -- estimate | contact | booking | manual
    referrer      text,
    utm_source    text,
    utm_medium    text,
    utm_campaign  text,
    landing_path  text,
    notes         text
);

-- One row per possible job. A returning client gets a new deal, not a reused one.
create table public.deals (
    id             uuid primary key default gen_random_uuid(),
    created_at     timestamptz not null default now(),
    updated_at     timestamptz not null default now(),
    contact_id     uuid not null references public.contacts on delete cascade,
    kind           text not null check (kind in ('website','webapp','role','other')),
    status         text not null default 'new'
                   check (status in ('new','booked','call_done','quoted','won','lost')),
    estimate_value integer,                   -- latest estimate, USD
    quoted_value   integer,                   -- what was put in writing
    final_value    integer,                   -- what was signed
    on_plan        boolean not null default false,
    lost_reason    text,                      -- price | timing | went_elsewhere | no_reply | not_a_fit
    follow_up_at   timestamptz,               -- "remind me" date
    closed_at      timestamptz
);

-- Each estimate from the builder. Several per deal if they come back and change it.
create table public.estimates (
    id            uuid primary key default gen_random_uuid(),
    created_at    timestamptz not null default now(),
    deal_id       uuid not null references public.deals on delete cascade,
    project_kind  text not null,              -- website | webapp
    selection     jsonb not null,             -- {"booking":1,"pages":8,...}
    total         integer not null,
    on_plan       boolean not null,
    months        integer,
    summary       text not null               -- readable text, same as the Cal notes
);

-- Filled in by the Cal.com webhook.
create table public.bookings (
    id            uuid primary key default gen_random_uuid(),
    created_at    timestamptz not null default now(),
    contact_id    uuid not null references public.contacts on delete cascade,
    deal_id       uuid references public.deals on delete set null,
    cal_uid       text not null unique,       -- Cal's booking uid, so webhook retries don't duplicate
    starts_at     timestamptz not null,
    status        text not null default 'scheduled'
                  check (status in ('scheduled','rescheduled','cancelled','no_show','completed'))
);

-- The existing contact form table, linked in.
alter table public.messages
    add column if not exists contact_id uuid references public.contacts on delete cascade,
    add column if not exists deal_id    uuid references public.deals on delete set null,
    add column if not exists source     text;

-- One timeline for everything, so a contact page is a single query.
create table public.activities (
    id            uuid primary key default gen_random_uuid(),
    created_at    timestamptz not null default now(),
    contact_id    uuid not null references public.contacts on delete cascade,
    deal_id       uuid references public.deals on delete cascade,
    type          text not null,              -- estimate | message | booking | booking_cancelled
                                              -- | status_change | email_sent | call | note
    body          text,
    meta          jsonb not null default '{}' -- e.g. {"from":"new","to":"booked"}
);

create index on public.deals (status, follow_up_at);
create index on public.activities (contact_id, created_at desc);
create index on public.bookings (starts_at);
```

## Deal status

```
new ──> booked ──> call_done ──> quoted ──> won
  └────────┴───────────┴────────────┴─────> lost
```

| Status      | Meaning                                  | Set by             |
| ----------- | ---------------------------------------- | ------------------ |
| `new`       | estimate or message in, no call booked   | `/api/contact`     |
| `booked`    | call is on the calendar                  | Cal.com webhook    |
| `call_done` | call happened                            | admin              |
| `quoted`    | written price sent (`quoted_value`)      | admin              |
| `won`       | signed (`final_value`, `closed_at`)      | admin              |
| `lost`      | gone (`lost_reason`, `closed_at`)        | admin              |

Every status change also writes a `status_change` activity with
`{"from": ..., "to": ...}` in `meta`.

## How data gets in

**Estimate submitted** (`PricingBuilder` → `/api/contact`, `source: 'estimate'`)
1. Upsert the contact on `email`. Attribution fields are set only on insert.
2. Reuse the contact's open deal (status not `won`/`lost`), or create one.
3. Insert the estimate and set `deals.estimate_value` to its total.
4. If the deal is still `new`, set `follow_up_at = now() + 48 hours`.
5. Add an `estimate` activity.

**Contact form** (`ContactForm` → `/api/contact`, `source: 'contact'`)
- Same as an estimate, but insert a `messages` row instead of an estimate.
  `kind: 'role'` messages still get a deal, with `kind = 'role'`.

**Cal.com webhook** (`BOOKING_CREATED`, `BOOKING_RESCHEDULED`, `BOOKING_CANCELLED`)
1. Find the contact by attendee email, or create one with `source = 'booking'`.
2. Upsert the booking on `cal_uid`.
3. On create: move the open deal to `booked` and clear `follow_up_at`.
4. On cancel: set the booking to `cancelled` and put the deal back to `new`
   with a follow-up date.
5. Add a `booking` or `booking_cancelled` activity.

**Admin**
- Status changes, values, `lost_reason`, `follow_up_at`, notes, and logged
  `call` / `email_sent` activities.

## Access

The anon key must not write to these tables directly: upserting contacts by
email needs update permission, which can't be given to the public safely.

- API routes and the Cal.com webhook use the **service role key**, server-only
  (`SUPABASE_SERVICE_ROLE_KEY`, never `NEXT_PUBLIC_`).
- `anon` gets **no policies** on any CRM table.
- `authenticated` (the admin session) gets full access.
- Verify the Cal.com webhook signature (`x-cal-signature-256`) before writing.

```sql
alter table public.contacts   enable row level security;
alter table public.deals      enable row level security;
alter table public.estimates  enable row level security;
alter table public.bookings   enable row level security;
alter table public.activities enable row level security;

-- Repeat for each table above (and messages).
create policy "admin full access" on public.contacts
    for all to authenticated using (true) with check (true);
```

## Useful queries

**Today's follow-ups**
```sql
select d.*, c.email, c.name
from deals d join contacts c on c.id = d.contact_id
where d.status not in ('won','lost')
  and d.follow_up_at <= now()
order by d.follow_up_at;
```

**Estimates that never booked**
```sql
select c.email, d.estimate_value, d.created_at
from deals d join contacts c on c.id = d.contact_id
where d.status = 'new'
  and exists (select 1 from estimates e where e.deal_id = d.id)
order by d.created_at desc;
```

**Win rate and revenue by source**
```sql
select c.source, c.utm_source,
       count(*)                                        as deals,
       count(*) filter (where d.status = 'won')        as won,
       sum(d.final_value) filter (where d.status = 'won') as revenue
from deals d join contacts c on c.id = d.contact_id
group by 1, 2
order by revenue desc nulls last;
```

**Most-picked features**
```sql
select key as feature, count(*)
from estimates, jsonb_object_keys(selection) as key
group by 1
order by 2 desc;
```

## Not stored

- IP addresses, user agents, or any fingerprinting.
- Visitors who used the builder but never gave an email: they're funnel data
  for analytics, not leads.
