# AGENTS.md

Project rules for Hermes and other coding agents working in `ECDurrant/mr-brown-preview`.

## Hermes and agent workflow

Hermes loads its persona from `SOUL.md` and reads this repo-root `AGENTS.md` for project rules. This repository does not contain `SOUL.md`.

Start with read-only inspection unless the current task explicitly asks for an edit. Keep reads targeted and token-efficient: open the files that answer the question, then stop.

Questions are investigation. Change files only when the task asks for a change.

## What lives in this repository

This is the public preview of the Mr Brown Bermuda website concept. GitHub description: "Public preview of the Mr Brown Bermuda website concept". Default branch: `main`.

The tree is a published Next.js static export plus one GitHub Actions workflow. GitHub Pages serves the committed files at https://ecdurrant.github.io/mr-brown-preview/.

This checkout is published output. Confirm that before editing:

- There is no `package.json`, lockfile, `next.config.*`, `app/`, `src/`, TypeScript config, test suite, or lint config.
- `_next/static/` holds hashed JS/CSS chunks, including a Turbopack runtime chunk.
- `index.txt`, `__next.*.txt`, and `_not-found/` are Next.js flight/RSC payload files.
- `.nojekyll` is present so GitHub Pages serves `_next/`.
- Built asset URLs in the HTML and Turbopack runtime use the `/mr-brown-preview/` prefix.

Published pages and assets:

- `index.html` — home concept page
- `404.html`, `404/index.html`, and `_not-found/index.html` — not-found output (these three HTML files currently match)
- `mr-brown/` — preview photos and logo
- `og.jpg`, `favicon.svg`, `file.svg`, `globe.svg`, `window.svg`
- `.github/workflows/a9-client-portal.yml` — the only workflow file in this repository

The live production site at https://mrbrownconstruction.com is a later site served through Railway and Cloudflare. Its current HTML does not match this preview. Next.js application source for this export, and source for that live production site, are not in this checkout. Related A9 portal and service-request code lives in other repositories, including `ECDurrant/A9-Web-Ecosystem` and `ECDurrant/a9-client-portal-sync`. Confirm the correct source tree with Eric before treating another repository as the editor for this preview.

Treat generated files as published output. Before overwriting HTML, `_next/` assets, photos, or other published files, inspect the current tree and confirm the task asks to change this preview snapshot.

The home page still contains placeholder reviews and unverified credential lines. Leave those unless the task asks to replace them with verified copy.

## Commands and automation

This repository has no install, build, test, lint, or format commands. Use only commands that exist in the tree.

GitHub Pages publishes the committed static files from `main` through the repository `pages-build-deployment` workflow.

`.github/workflows/a9-client-portal.yml` ("Keep A9 client portal updated") runs on push to `main` and on `workflow_dispatch`. It calls `ECDurrant/a9-client-portal-sync/.github/workflows/client-portal-sync.yml@main` with repository variables and secrets named `A9_CLIENT_*`. Leave that workflow unchanged unless Eric asks to change it.

## Change discipline

- Work in an isolated branch or worktree. Keep `main` unchanged until Eric explicitly approves a merge.
- Preserve Eric's existing work and any concurrent or unmerged work. Resetting, cleaning, overwriting, or deleting uncertain files to get a clean tree is out of scope.
- Change only what the current task asks for.
- Add gates, CI workflows, checks, or other restrictions only when Eric asks for them.
- Open a pull request for review. Merge PRs or push to `main` only with Eric's explicit go-ahead.
- When Eric does approve a merge: squash merge, and keep the branch.

## Verification

Never claim COMPLETE without evidence from the actual files or the published preview.

Report status plainly:

- `IMPLEMENTED` — the requested edit is in the working tree or branch
- `TESTED` — a real check ran (for this repository, that usually means inspecting the changed files and, when relevant, the GitHub Pages preview)
- `VERIFIED` — the published or requested target was checked and matched the claim
- `BLOCKED` — the next required step cannot proceed; say why

A file write is `IMPLEMENTED`. It is `VERIFIED` only after the relevant target has been checked.
