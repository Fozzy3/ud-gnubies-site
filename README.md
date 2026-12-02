<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="GNUBIES: Sign-up site for GLUD's GNU/Linux beginners course"></p>

A one-page sign-up site for GNUBIES 2024-III, the GNU/Linux beginners course run by GLUD, the free-software academic group of Universidad Distrital Francisco José de Caldas. It explains the course and collects registrations. It was published at [gnubies.glud.org](http://gnubies.glud.org/) in August and September 2024.

> **Status:** finished in 2024. Kept as an archive; not maintained. The custom domain no longer resolves.

## What it does

- Explains what a "Gnubie" is, what the course covers and who it is for.
- Registration form in React: name, email, phone, Telegram user, student or not (with student code or current occupation), reason to join and preferred schedule.
- Checks that at least one schedule is chosen, saves the answer to a Firestore `registrations` collection and sends the user to a thank-you page.

```mermaid
flowchart LR
  U["Visitor"] --> P["Astro page + React form"]
  P -- "addDoc" --> F[("Firebase Firestore: registrations")]
  P --> T["Thank-you page"]
```

## Stack

Astro 4 · React 18 · Tailwind CSS · TypeScript · Firebase Firestore · GitHub Actions and GitHub Pages

## Run it

Untested since 2024.

```bash
npm install
npm run dev
```

Pushes to `main` deploy to GitHub Pages through `.github/workflows/astro.yml`.

## Structure

```
src/pages/index.astro         course page
src/pages/thank-you.astro     page after sign-up
src/components/Header.astro   course description
src/components/FeedBackForm.tsx  registration form and Firestore write
src/layouts/Layout.astro      base layout
public/                       GLUD and UD logos, favicon
```

## Credits

Carlos Mora.
