<div align="center">

<a href="https://hanon-fansite.vercel.app">
  <img src="public/assets/og-image.jpg" alt="Hanon fan site — Hanon with her crown and a big penguin, under the blue Hanon logo" width="100%">
</a>

# Hanon Fan Site · はのんファンサイト

**An unofficial, non-profit, bilingual fan site for Hanon (はのん)** 🐧🩵<br>
ハコニワリリィ・StellaPhizz のボーカル、はのんの非公式・非営利ファンサイト

<sub>By <a href="https://moekoworks.vercel.app">Moeko Works</a> · sister site of the <a href="https://github.com/PastelSalt/kotoha-fansite">Kotoha fan site</a></sub>

<br>

[![Live site](https://img.shields.io/badge/live-hanon--fansite.vercel.app-5aa9e6?style=for-the-badge&logo=vercel&logoColor=white)](https://hanon-fansite.vercel.app)
[![Status: production](https://img.shields.io/badge/status-production-e8b94a?style=for-the-badge)](https://hanon-fansite.vercel.app)

[![No build step](https://img.shields.io/badge/build-none%20(HTML%20%2B%20ES%20modules)-8cc8f0)](#tech-stack)
[![Vercel Functions](https://img.shields.io/badge/Vercel-Functions-000000?logo=vercel&logoColor=white)](https://vercel.com)
[![Neon Postgres](https://img.shields.io/badge/Neon-Postgres-00e599?logo=postgresql&logoColor=white)](https://neon.tech)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-fan%20art-3448c5?logo=cloudinary&logoColor=white)](https://cloudinary.com)
[![License: MIT (code)](https://img.shields.io/badge/license-MIT%20(code)-2f6fae)](LICENSE)
[![Bilingual](https://img.shields.io/badge/lang-日本語%20%7C%20English-ff9ec7)](#features)

[**Visit the site**](https://hanon-fansite.vercel.app) ·
[Features](#features) ·
[Tech stack](#tech-stack) ·
[Run it locally](#run-it-locally) ·
[Corrections & removals](#corrections-and-removals)

</div>

---

## About

Hanon (はのん) sings in the duo **HaKoniwalily (ハコニワリリィ)** with Kotoha and in the music trio **StellaPhizz**, and is
a HoneyWorks guest vocalist. This fan site gathers her streams, news, discography and fan art in one place, in Japanese
and English.

Its design, **"Sazanami Scrapbook"** (さざなみ means ripples), is the Kotoha site's scrapbook in Hanon's colours: paper
notes taped onto fan art, die-cut stickers, washi tape and stamps, in blue and penguin gold, with her penguin mark,
ripples, water drops and stars.

It's made by a fan, for fans: no ads, no tracking cookies, no money involved, and fan art is always credited.

## Features

### For visitors

- 🐧 **Arrive in style.** An artwork loader with real progress, then an iris opens onto Home.
- 🌐 **Read in your language.** Japanese or English, switchable at any time.
- 📻 **Catch the next stream.** A flip-digit countdown to her regular #はのらじ streams (Mondays and Thursdays, 21:00 JST),
  shown in your local time, with this week's schedule.
- 💙 **Get to know Hanon.** A profile with her activities across HaKoniwalily, StellaPhizz and HoneyWorks.
- 📰 **News and discography.** Everything newest first, with NEW stamps and privacy-enhanced YouTube embeds.
- 🖼️ **Browse fan art.** A masonry gallery with a lightbox, every piece credited to its artist and source.
- ✨ **Turn motion off.** A Motion switch that also respects the device's reduced-motion setting.
- 🎉 **Celebrate.** Confetti on her birthday (March 6) and her VTuber debut anniversary (July 9).

### For the admins

- 🔐 **Sign in safely.** Argon2id passwords, leaked-password checks, and lockouts after repeated failures.
- 📝 **Publish content.** News, releases and fan art, with drafts; fan art uploads go straight to Cloudinary.
- ♻️ **Never lose anything.** Deleting archives an item with the reason; anything can be restored.
- 📊 **Watch the numbers.** A dashboard with an activity log and cookieless visitor statistics.

## Tech stack

| Layer     | Choice                                                                                                                         |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Front end | **No build step**: semantic HTML, modern CSS and native ES modules in `public/`                                                 |
| Motion    | [GSAP](https://gsap.com) 3.15 with SplitText, [canvas-confetti](https://github.com/catdad/canvas-confetti), loaded from a CDN with Subresource Integrity |
| Back end  | Four grouped [Vercel Functions](https://vercel.com/docs/functions) on Node.js: `public`, `auth`, `admin`, `track`              |
| Database  | [Neon](https://neon.tech) Postgres with plain SQL migrations; an in-memory [PGlite](https://pglite.dev) copy for local previews |
| Media     | [Cloudinary](https://cloudinary.com) for fan art; privacy-enhanced YouTube embeds                                               |
| Analytics | First-party and cookieless: a salted visitor hash, IPs never stored                                                             |
| Hosting   | [Vercel](https://vercel.com) with a strict Content Security Policy, Subresource Integrity and HSTS                             |

```mermaid
flowchart LR
  visitor([Visitor]) -->|static pages| cdn[Vercel CDN]
  visitor -->|content| public["/api/public"]
  visitor -->|visit counts| track["/api/track"]
  admin([Admin]) -->|password + session| auth["/api/auth"]
  admin --> adminapi["/api/admin"]
  public --> db[(Neon Postgres)]
  track --> db
  auth --> db
  adminapi --> db
  adminapi -->|signed uploads| cloudinary[Cloudinary]
```

## Run it locally

**Requirements:** Node.js 22 or newer.

You can preview the whole public site without a database: with no `DATABASE_URL`, the public API serves the seed
content from an in-memory Postgres (PGlite).

```bash
git clone https://github.com/PastelSalt/hanon-fansite.git
cd hanon-fansite
npm install
node scripts/dev-server.js        # http://localhost:3000
```

The admin panel and sign-in need a real database:

```bash
cp .env.example .env.local        # fill in the values; never commit this file
npm run db:migrate && npm run db:seed
npm run admin:bootstrap           # creates the Owner account once
node --env-file=.env.local scripts/dev-server.js
```

<details>
<summary><b>All scripts</b></summary>

| Command                   | What it does                                                                              |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| `npm run dev`             | `npx vercel dev`                                                                          |
| `npm run db:migrate`      | Apply the ordered SQL migrations in `db/migrations/` (`npm run db:status` lists them)     |
| `npm run db:seed`         | Run the idempotent `db/seed.sql`                                                          |
| `npm run admin:bootstrap` | Create the Owner account from the bootstrap values in `.env.local`                        |
| `npm run gallery:seed`    | Seed credited fan artworks (idempotent)                                                   |
| `npm run images:optimize` | Turn the originals in `assets/` into WebP in `public/assets/`                             |
| `npm run prelaunch:reset` | Dry run of a full reset; `-- --yes-reset-everything` runs it (only right before a launch) |
| `node scripts/perf/*.js`  | Headless-Chrome checks: scroll smoothness, behaviour suite, admin smoke test, screenshots |

</details>

## Project structure

```text
public/      the static site: index.html, login.html, admin.html, css/ (v2/ is the design system), js/, locales/, assets/
api/         Vercel Functions, grouped: public, auth, admin, track
lib/         shared server code: database, auth, passwords, validation, analytics, Cloudinary
db/          SQL migrations and the seed
scripts/     migrate, seed, admin bootstrap, image optimisation, local dev server and PGlite preview, perf checks
docs/        design system and Japanese review list; plans/ holds the spec (FORHANON.md) and the build log
assets/      source artwork (backgrounds, icons, model)
```

## Corrections and removals

Spotted a mistake or a missing credit, or want something taken down? Removal requests are honoured, no questions asked.

- **Artists and rights holders:** use the [Moeko Works contact form](https://moekoworks.vercel.app/contact).
- **Fixes and suggestions:** [open an issue](https://github.com/PastelSalt/hanon-fansite/issues).
- **Security problems:** please report privately, see [SECURITY.md](SECURITY.md).

## Credits

- **Hanon** (はのん), for the music. 🐧
- Character design by **はなあられ**, modeling by **鍋公かお**; model and name logo © **AiceClass**.
- Background artists are credited in the site footer and in `public/js/public/data.js`; fan art © each artist.
- Japanese text written by the developer is listed for native review in [docs/JA_REVIEW_LIST.md](docs/JA_REVIEW_LIST.md).
- Made by [Moeko Works](https://moekoworks.vercel.app).

## License

The **source code** is released under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for what it doesn't cover.

The **content is not**: Hanon's name, likeness, model and logo, the background and fan art, and video and song titles,
thumbnails and media belong to their respective owners and are used here non-commercially as a fan tribute. If you
reuse the code, replace the content with your own.

<div align="center">
<br>
<sub>This is an unofficial fan project. It is not affiliated with or endorsed by Hanon, HaKoniwalily, StellaPhizz,
HoneyWorks or AiceClass.</sub>
<br><br>
<sub>🐧🩵</sub>
</div>
