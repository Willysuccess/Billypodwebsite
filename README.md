# Billypod Student Innovation

A static-first, responsive website for Billypod Education Foundation's practical innovation programme. Students examine existing products, services and systems, identify opportunities, and develop ideas using structured innovation techniques guided by their innovation instructor.

## Project layout

- `public/` — site shell, app code, styles, route manifest, optimized authentic photos, concept illustrations and outreach workshop videos.
- `server.js` and `package.json` — dependency-free local preview server (`npm start`).
- `vercel.json` — SPA rewrite so direct visits to nested routes resolve to the app shell.
- `CONTENT-STATUS.md` — verified facts and publication boundaries.
- `DEPLOYMENT.md` — setup instructions for GitHub and Vercel.

## Run locally

Requires Node.js 18 or later. From the project root:

```sh
npm start
```

Then open `http://localhost:3000`. There are no dependencies to install.

## Vercel

Create a new GitHub repository and place this project's contents at the repository root so the structure is `public/`, `vercel.json`, `package.json`, and `server.js` side by side. In Vercel, import the repository with Root Directory `./` and Framework Preset `Other`. Use `public` as Output Directory if Vercel requires an explicit value. The build is static and does not require an install or build command. See `DEPLOYMENT.md`.

## Main routes

`/`, `/projects`, `/schools`, `/media`, `/get-involved`. Legacy routes redirect in the browser to these canonical pages. Keep `public/manus-routes.json` in sync with `public/app.js` if routes change.

## Content boundaries

Reach and school names are documented in `CONTENT-STATUS.md`. The four projects are student explorations and concepts, not claims of built prototypes or tested products. Outreach recordings are workshop documentation, not testimonials. Student and school-management testimonials are in preparation.
