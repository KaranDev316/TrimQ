# TrimQ

A first-come-first-served queue for a single barber, built for a local barber in Ahmedabad who was managing customers through WhatsApp and memory. The app is labelled "HairQueue" in the interface.

[Live demo](https://trim-q-two.vercel.app)

## What it does

**Customers** join with a name, phone number and location, with no account. They get a booking number, see their position and estimated wait, and can cancel.

**The barber** logs in to a dashboard to add walk-ins, start and complete haircuts, cancel bookings and close the queue to new customers.

## Design decisions

- **Positions are calculated, not stored.** A customer's place comes from the order of active bookings, so a cancellation needs no renumbering.
- **Phone numbers are normalised to E.164.** The same number typed in different formats finds the same customer, which is how duplicate active bookings are caught.
- **Lookup reveals little.** An unknown number and a number with no active booking return the same answer, so the form does not disclose who is registered.
- **Access is limited at two levels.** Barber API routes require a valid session, and Supabase row-level security policies restrict direct database access.

## Stack

Next.js (App Router, JavaScript), Supabase for PostgreSQL and authentication, Tailwind CSS, and `libphonenumber-js`.

## Run locally

You need Node.js 20 or newer and a Supabase project.

```bash
git clone https://github.com/KaranDev316/TrimQ.git
cd TrimQ
npm install
```

Run the SQL files in `supabase/` in filename order, then create a user in Supabase Auth for the barber. Add `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

The service role key bypasses row-level security. Keep it on the server and never give it a `NEXT_PUBLIC_` name.

```bash
npm run dev
```

## Known limits

- Wait time assumes 55 minutes per person ahead instead of using past haircuts.
- The duplicate-booking and one-haircut-at-a-time rules are checked in application code. Two simultaneous requests could pass both checks, so the next step is to enforce them with partial unique indexes.
- There are no automated tests yet.
