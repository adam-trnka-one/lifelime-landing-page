# Moving lifeli.me off Lovable

Status 2026-12-06: prepared, not switched. The live site still runs on Lovable.

- Netlify project `lifelime-landing` is created with its Supabase env vars; link this repo to it in Netlify (Build & deploy > Link repository).
- The waitlist now lives in the shared Supabase project `lifelime-web` (paused until switch day).
- The full switch-day checklist (auth URLs, edge functions, secrets, DNS) is in `MIGRATION.md` of the private `mylifelime` repo.
