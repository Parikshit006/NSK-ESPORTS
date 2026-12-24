# NSK ESPORTS

**Register teams, verify entries and publish live Free Fire MAX standings for college events.**

![React](https://img.shields.io/badge/React-9A1218?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-313946?style=flat-square) ![Cloudinary](https://img.shields.io/badge/Cloudinary-475569?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-7A4044?style=flat-square)

[Tournament day](#tournament-day) · [Architecture](#architecture) · [Follow a published score](#follow-a-published-score) · [Route guide](#route-guide) · [Local setup](#local-setup) · [Maintaining score entry](#maintaining-score-entry) · [Smoke test](#smoke-test)

This is the Supabase-backed version of NSK ESPORTS. College organizers can publish tournament pages, review entries, release room details and update standings while players follow the event on their phones.

**Event experience** — during a tournament with 12 registered teams, the platform handled approximately 10,000 API calls across the day. That figure describes one event, not a peak throughput benchmark.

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
 C --> E[Published result rows]
 E -->|Poll| A
 A --> F[Cloudinary banners]
```

Keep payment proof private and banner assets public. Check database and storage policies with a separate participant account before opening registration.

## Follow a published score

```mermaid
sequenceDiagram
    participant Admin as Organizer
    participant DB as Supabase
    participant UI as Leaderboard
    Admin->>DB: Save match results
    Admin->>DB: Publish match
    loop Every five seconds with a tournament ID
        UI->>DB: Read eligible teams and published results
        DB-->>UI: Teams and match rows
        UI->>UI: Sum points and kills then rank
    end
```

[useLeaderboard](src/hooks/useLeaderboard.js) refreshes through [usePolling](src/hooks/usePolling.js). The five-second interval is the requested refresh cadence. The visible delay also depends on the browser and network.

The [data service](src/services/dataService.js) includes confirmed and disqualified teams, filters out unpublished matches, groups rows by team and sorts by total points, then kills. A disqualified team is placed after the ranked teams and receives a rank of −1.

## Route guide

| URL | Audience | Responsibility |
| --- | --- | --- |
| `/tournament/:slug` | Everyone | Tournament overview |
| `/tournament/:slug/register` | Captains | Team registration |
| `/tournament/:slug/portal` | Teams | Participant portal |
| `/tournament/:slug/rules` | Players | Event rules |
| `/tournament/:slug/leaderboard` | Spectators | Published standings |
| `/admin/*` | Organizers | Event administration |

## Local setup

1. Install Node.js and run `npm ci` from the repository root.
2. In a fresh Supabase project, inspect and apply [the initial schema](supabase/migrations/001_initial_schema.sql) followed by [QR and storage changes](supabase/migrations/002_qr_code_and_storage.sql).
3. Check the `payment-screenshots` and `tournament-banners` buckets. Configure email authentication and a test organizer account.
4. Create a Cloudinary upload preset for tournament banners. Set the Supabase URL, public client key, Cloudinary cloud name and upload preset in `.env.local` using [.env.example](.env.example). Vite exposes client variables to the browser. Keep service credentials on the server.
5. Run `npm run dev` and open the Vite URL.

## Maintaining score entry

The [OCR engine](src/components/admin/ocr/freeFireOcrEngine.js) parses scoreboard text. [Name matching](src/utils/fuzzyMatch.js) handles differences in player names, while the [scoring module](src/utils/scoring.js) applies scoring rules. Review ambiguous names against the original screenshot before publishing.

Run `node tests/ocrPipeline.test.js` to exercise the [regression suite](tests/ocrPipeline.test.js). It includes decorative player names, duplicate handling, squad grouping and point calculations.

| Symptom | Check first |
| --- | --- |
| A match is missing from totals | Verify its publication state and the tournament ID. |
| Two teams have equal points | Compare total kills before changing the sort. |
| A player matches the wrong squad | Inspect the normalized name and roster before adjusting similarity thresholds. |
| Scores appear stale | Check the polling request, returned error and last successful update. |

## Smoke test

Register two fictional teams, review their entries and submit a match result. Open the public standings in a second browser to verify the ordering and live update. Check that neither team can read the other team’s payment evidence.

Run `npm run build` followed by `npm run preview` to inspect the production bundle.

## Project links

[Application source](src/) · [Database migrations](supabase/migrations/) · [Tests](tests/) · [Vercel configuration](vercel.json)

The existing project documentation identifies the license as MIT.

[Earlier project notes](https://github.com/Parikshit006/NSK-ESPORTS/blob/2a12212ffe78cdf1b549ae9bf51ee1c4f40756d6/README.md)
