# Edgar Delacruz — Contact Ledger (web app)

Standalone public web app built from `~/workspace/contact-ledger/all-messages-ledger.txt`
(142 contacts, snapshot Nov 30, 2026). Searchable, filterable by platform and by
status (Green / Red / Open), color-coded, expandable rows with what each person
said and the response. Counts header: total, green, red, open, invites booked.

## Files
- `publish/index.html` — the whole app (data embedded; this is the deploy folder content)
- `publish/data.json` — the same 142 records as JSON
- `publish/netlify.toml` — Netlify publish config (publish = ".")
- `data.json`, `index.html` (root copies), `parse_ledger.py`, `build_app.py` — build pipeline
- `supabase/schema.sql` — `contacts` table + read-only RLS SELECT policy
- `supabase/seed.sql` — INSERT statements for all 142 records

## Data source today
The dataset is EMBEDDED in `index.html` (identical content to the Supabase seed).
The app already contains the Supabase client wiring: when `SUPABASE_URL` and
`SUPABASE_ANON_KEY` at the top of the script block in `index.html` are filled in,
it reads live from the Supabase `contacts` table and falls back to the embedded
data if the fetch fails. Swapping in Supabase is that one config change only.

## To wire the live Supabase backend (one sign-up, ~3 minutes, free)
1. Go to https://supabase.com and sign up / sign in (free tier).
2. Create a project (any name, e.g. `contact-ledger`).
3. In the project's SQL Editor, run `supabase/schema.sql`, then `supabase/seed.sql`.
4. Copy the project URL and the `anon` public key (Project Settings → API) into
   the `SUPABASE_URL` / `SUPABASE_ANON_KEY` constants in `index.html` and redeploy.
   (The anon key is safe to ship in the page: RLS allows SELECT only.)

## To deploy on Netlify (one sign-up, free)
Option A — drag & drop: sign up at https://app.netlify.com, then drag the
`publish/` folder onto the Netlify "Sites" page. It goes live immediately at a
`*.netlify.app` URL.
Option B — Git import: this same folder is pushed to the GitHub repo
`de0la0cruz/contact-ledger`; in Netlify choose "Import from Git", pick that repo,
publish directory `.`, no build command.
