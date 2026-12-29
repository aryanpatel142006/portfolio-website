<div align="center">

# aryan.is-a.dev

<h3>A portfolio that answers back.</h3>

<p>An editorial one-page site with a chatbot that knows my resume, and a hidden side for the curious.</p>

<p>
<a href="https://aryan.is-a.dev"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Visit%20the%20site-1f6feb?style=for-the-badge" alt="Visit the site" height="36"></a>
</p>

<p>
<img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16">
<img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Tailwind_CSS-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
<img src="https://img.shields.io/badge/Gemini-8e75b2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/Supabase-3fcf8e?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
</p>

<a href="https://aryan.is-a.dev"><img src="docs/images/preview.gif" width="80%" alt="Scrolling through aryan.is-a.dev"></a>

<sub>
<a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
<a href="#run-it">Run it</a> &nbsp;·&nbsp;
<a href="#project-structure">Structure</a>
</sub>

</div>

<br>


## What it does

- **Ask the resume a question.** A streaming chatbot answers from the same data that builds the page.
- **Case studies** with a drawn figure and one headline number for each project.
- **Light and dark themes**, a ⌘K command palette and reduced motion for people who prefer it.
- **A hidden off-duty section** with a song shelf, live anime stats, 3D models and a guest book. Finding it is part of the
  fun.

## Screenshots

| Home | Toolkit and chatbot |
|---|---|
| ![Home page](docs/images/hero.webp) | ![Toolkit and the resume chatbot](docs/images/toolkit.webp) |
| **Case studies** | **On a phone** |
| ![Case studies for VoxIQ and HerLaunch](docs/images/work.webp) | <img src="docs/images/phone.webp" width="45%" alt="Home page on a phone"> |

## How it works

![One content file feeds the page sections and the chatbot prompt; Spotify, AniList and Supabase are resolved on the server](docs/images/how-it-works.svg)

- **One source of truth.** Everything about me is in [`lib/content.ts`](lib/content.ts). The page renders it and the chatbot's
  prompt is built from it, so the two cannot disagree.
- **A chatbot that stays up on free tiers.** Requests go down a ranked list of models. A rate-limited model sits out for 90
  seconds while the next one answers.
- **Integrations that fail quietly.** Without its keys, a feature hides itself and the rest of the site still renders.
- **A guest book that respects visitors.** Notes appear only after approval, and rate limiting uses a one-way hash of the IP
  address.

## Run it

```bash
git clone https://github.com/aryanpatel142006/portfolio-website.git
cd portfolio-website
npm install
cp .env.example .env.local     # every key is optional
npm run dev                    # http://localhost:3000
```

| Feature | Keys |
|---|---|
| Chatbot | `AI_GATEWAY_API_KEY` or `GOOGLE_GENERATIVE_AI_API_KEY` |
| Now listening | `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REFRESH_TOKEN` |
| Guest book | `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, and the table in `supabase/feedback.sql` |
| Analytics | `NEXT_PUBLIC_POSTHOG_KEY` |

[`.env.example`](.env.example) explains each one, including the guest book's admin settings.

## Project structure

```
portfolio-website/
├── lib/content.ts    all the content
├── app/              the page, admin view and API routes
├── components/       page sections
│   └── fx/           motion, night sky and 3D stage
├── lib/              Spotify, AniList and guest book clients
└── supabase/         guest book table
```
