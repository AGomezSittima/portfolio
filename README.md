<div align="center">

# Álvaro Gómez Sittima — Portfolio

My personal site. It covers my projects, professional experience and CV, in
Spanish and English.

[**agomezsittima.dev**](https://agomezsittima.dev)

[![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)](https://astro.build)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Netlify](https://img.shields.io/badge/Netlify-deployed-00C7B7?logo=netlify&logoColor=white)](https://www.netlify.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

<br />

<a href="https://agomezsittima.dev">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset=".github/assets/screenshot-dark.png"
    />
    <img
      src=".github/assets/screenshot-light.png"
      alt="The portfolio's home page, showing the hero section with name, summary and contact buttons"
      width="100%"
    />
  </picture>
</a>

</div>

## Features

- **Bilingual.** Spanish by default and English, each with its own localized
  routes.
- **Light and dark themes.** A Liquid Glass look, with view transitions between
  pages.
- **Contact form.** Built on Astro Actions and delivered through Brevo's
  transactional email API. A honeypot field and a server-signed time token
  filter out spam without a CAPTCHA.
- **Downloadable CV.** The resume is available in both languages.
- **Generated social cards.** Open Graph images for each language are rendered
  at build time with Satori and resvg.
- **Static and fast.** The site is prerendered, and React is shipped only for
  the interactive islands.

## Tech stack

| Area       | Tools                                                                                                             |
| :--------- | :---------------------------------------------------------------------------------------------------------------- |
| Framework  | [Astro](https://astro.build), [React](https://react.dev), [TypeScript](https://www.typescriptlang.org)            |
| Styling    | [Tailwind CSS](https://tailwindcss.com), [shadcn/ui](https://ui.shadcn.com), [Radix UI](https://www.radix-ui.com) |
| Icons      | [Lucide](https://lucide.dev)                                                                                      |
| Forms      | [TanStack Form](https://tanstack.com/form), [Zod](https://zod.dev), [Brevo](https://www.brevo.com)                |
| OG images  | [Satori](https://github.com/vercel/satori), [resvg](https://github.com/yisibl/resvg-js)                           |
| Hosting    | [Netlify](https://www.netlify.com)                                                                                |
| Formatting | [Prettier](https://prettier.io), with plugins that sort imports and Tailwind classes                              |

## Getting started

### Prerequisites

- Node.js 22.23 or later (Netlify builds with Node 24)
- pnpm 10 or later

### Setup

```bash
git clone https://github.com/AGomezSittima/portfolio.git
cd portfolio
pnpm install
cp .env.example .env
pnpm dev
```

The site runs at <http://localhost:4321>.

### Environment variables

The variables are typed in `astro.config.mjs` and read through `astro:env`.
Prerendered pages load the contact action, so the contact form secrets are
needed at build time as well as at runtime.

| Variable              | Required | Description                                                         |
| :-------------------- | :------: | :------------------------------------------------------------------ |
| `SITE_URL`            |   Yes    | Public URL of the deployed site                                     |
| `EMAIL`               |   Yes    | Contact email shown on the site                                     |
| `BUCKET_CV_URL`       |   Yes    | Base URL where the CV PDFs are hosted                               |
| `BREVO_API_KEY`       |   Yes    | Brevo API key used to send contact messages                         |
| `CONTACT_TO_EMAIL`    |   Yes    | Address that receives contact messages                              |
| `CONTACT_FROM_EMAIL`  |   Yes    | Sender address on a Brevo-authenticated domain                      |
| `CONTACT_FORM_SECRET` |   Yes    | Secret that signs the form's time token (`openssl rand -base64 32`) |
| `BUCKET_IMAGES_URL`   |    No    | Base URL for the avatar and portrait images                         |
| `GITHUB_URL`          |    No    | GitHub profile URL                                                  |
| `LINKEDIN_URL`        |    No    | LinkedIn profile URL                                                |
| `OPEN_TO_WORK`        |    No    | Shows the "Open to work" badge (`true` / `false`, default `false`)  |

## Scripts

| Command               | Description                                 |
| :-------------------- | :------------------------------------------ |
| `pnpm dev`            | Start the dev server at `localhost:4321`    |
| `pnpm build`          | Build the production site to `./dist/`      |
| `pnpm type`           | Type-check the project with `astro check`   |
| `pnpm prettier`       | Format the codebase                         |
| `pnpm netlify:dev`    | Run the site through the Netlify dev server |
| `pnpm netlify:serve`  | Serve the production build locally          |
| `pnpm netlify:deploy` | Deploy to Netlify                           |

## Project structure

```text
src/
├── actions/        # Astro Actions (contact form and its schema)
├── assets/         # Project thumbnails and brand logos
├── components/
│   ├── portfolio-sections/   # Page sections (hero, experience, projects…)
│   └── ui/                   # shadcn/ui-based design system
├── hooks/          # React hooks for the contact form
├── i18n/
│   └── data/       # Content per section, as es.json and en.json
├── layouts/        # Base layout
├── lib/            # Utilities and the OG image template
├── pages/
│   ├── [...lang]/  # Localized routes (home, privacy)
│   └── og/         # Open Graph image endpoint
└── styles/         # Global styles and theme tokens
```

All of the site's text lives in `src/i18n/data`, and project thumbnails live in
`src/assets/projects`. Editing content doesn't require any changes to the
components.

## License

The source code is released under the [MIT License](LICENSE). Personal content
(text, images and the CV) is not covered by it, and all rights to it are
reserved.
