# Home list

A shared buying list for one home. Built with Next.js, for Vercel, with a Neon Postgres database.

The app needs one setting, `DATABASE_URL`, which Vercel fills in when a Neon database is connected.
It creates its own tables and its own notification keys the first time it is opened.

- `lib/flow.js` holds the rules: every buyer is asked at once, what approve, deny and brought do.
- `lib/push.js` sends alerts to phones. `public/sw.js` shows them.
- `app/` holds the screens.
- `npm test` runs every rule against an empty database (see the top of `tests/flow.test.mjs`).
