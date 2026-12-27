# JengaHacks

The website for JengaHacks 2026, a 36-hour hackathon in Nairobi, Kenya, on February 21–22, 2026.

![The JengaHacks home page, with the event name, dates and a Register Now button](e2e/visual-regression.spec.ts-snapshots/homepage-hero-chromium-darwin.png)

This is Kate Kuehl's fork of [vin-sipoi/jengahacks](https://github.com/vin-sipoi/jengahacks).

## What's in it

- **Public pages:** event details, schedule, sponsors, prizes, judges and mentors, FAQ, a blog and a sponsorship page
- **Two languages:** English and Swahili
- **Admin area** (`/admin`): registrations and statistics, for people with the admin role

## Built with

React 18, TypeScript, Vite, Tailwind CSS and shadcn/ui, with Supabase for sign-in and data.

## Run it

You need Node.js 24 and pnpm 10, the versions CI uses.

```bash
git clone https://github.com/katekuehl/jengahacks.git
cd jengahacks
pnpm install
cp example.env .env
pnpm dev # http://localhost:8080
```

The public pages work with the placeholder values in `.env`. The admin area needs a real Supabase project: set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. `example.env` explains the other settings.

The database tables and Edge Functions aren't in this repo, so the admin area won't work with a new Supabase project.

## Check your changes

```bash
pnpm exec tsc --build # types
pnpm lint
pnpm test:run         # unit tests
pnpm build
```

CI runs all four on every pull request. The browser tests run separately with `pnpm test:e2e`. See [e2e/README.md](e2e/README.md).

## Where things are

| Path | What is in it |
| --- | --- |
| `src/pages/` | One file per page |
| `src/components/` | Page sections. `ui/` has the shadcn/ui parts and `admin/` the admin area |
| `src/locales/` | The text in English (`en.json`) and Swahili (`sw.json`) |
| `src/content/` | Blog posts in each language |
| `src/lib/` | Supabase queries, translations, logging and other helpers |
| `scripts/` | Database and file backups. See [scripts/README.md](scripts/README.md) |

## License

All rights reserved. This project is not open source. See [LICENSE](LICENSE).
