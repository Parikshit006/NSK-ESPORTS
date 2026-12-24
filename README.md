# NSK ESPORTS

**Register teams, verify entries and publish live Free Fire MAX standings for college events.**

![React](https://img.shields.io/badge/React-9A1218?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-313946?style=flat-square) ![Cloudinary](https://img.shields.io/badge/Cloudinary-475569?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-7A4044?style=flat-square)

[Tournament day](#tournament-day) · [Architecture](#architecture) · [Local setup](#local-setup) · [Smoke test](#smoke-test) · [Project links](#project-links)

## Tournament day

| Participant | Workflow |
| --- | --- |
| Organizer | Create an event, set entry rules and review registrations |
| Captain | Submit the roster and payment evidence where required |
| Scorer | Record match results and check leaderboard updates |
| Spectator | Follow public standings without an organizer account |

## Architecture

```mermaid
flowchart LR
 A[React client] --> B[Supabase Auth]
 A --> C[PostgreSQL]
 A --> D[Storage]
 C --> E[Realtime updates]
 E --> A
 A --> F[Cloudinary banners]
```

Keep payment proof private and banner assets public. Check database and storage policies with a separate participant account before opening registration.

## Local setup

1. Install Node.js and run `npm ci` from the repository root.
2. In a fresh Supabase project, inspect and apply [the initial schema](supabase/migrations/001_initial_schema.sql) followed by [QR and storage changes](supabase/migrations/002_qr_code_and_storage.sql).
3. Check the `payment-screenshots` and `tournament-banners` buckets. Configure email authentication and a test organizer account.
4. Create a Cloudinary upload preset for tournament banners. Set the Supabase URL, public client key, Cloudinary cloud name and upload preset in `.env.local` using [.env.example](.env.example). Vite exposes client variables to the browser. Keep service credentials on the server.
5. Run `npm run dev` and open the Vite URL.

## Smoke test

Register two fictional teams, review their entries and submit a match result. Open the public standings in a second browser to verify the ordering and live update. Check that neither team can read the other team’s payment evidence.

Run `npm run build` followed by `npm run preview` to inspect the production bundle.

## Project links

[Application source](src/) · [Database migrations](supabase/migrations/) · [Tests](tests/) · [Vercel configuration](vercel.json)

The existing project documentation identifies the license as MIT.

[Earlier project notes](https://github.com/Parikshit006/NSK-ESPORTS/blob/2a12212ffe78cdf1b549ae9bf51ee1c4f40756d6/README.md)
