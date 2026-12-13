# Changes

## 2026-12-13 - Italian localization (branch feat/italian-locale)

- Added the `it` dictionary to `src/lib/i18n.ts` (web form, portal, help center, CSAT, emails).
- AI reply drafts use Italian for `it` workspaces (`src/lib/ai.ts`).
- Updated the language lists in onboarding, README, user guide and website.
- Added an `it-IT` negotiation assertion in `test/i18n.test.ts`.

## 2026-12-13 - `pnpm dev` works on a fresh clone (branch fab-features)

- The `dev` script now applies the local D1 migrations before starting `wrangler dev`. Without this every page returned 500 (`no such table: workspaces`).


## 2026-12-13 - Europe/Rome time zone suggestion (branch fab-features)

- Added `Europe/Rome` to the business hours time zone suggestions in Settings > SLA (`src/views/settings.tsx`).
- Added a test in `test/settings.test.ts`.
- Upstream PR: https://github.com/Aswincloud/flaredesk/pull/11
