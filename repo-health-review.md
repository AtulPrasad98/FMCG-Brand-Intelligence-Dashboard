# Repo health review — AtulPrasad98

Reviewed 1 December 2026. Five public repositories, checked for exposed secrets, committed
environment files, licence and documentation coverage, live-site health, deployment status,
and everyday maintenance signals. Nothing is committed or changed on GitHub by this review.

## The short version

| Order | Repository | Security | Professional polish | Do this first |
|---|---|---|---|---|
| 1 | **TalentPulseAI** | Nothing in it | Empty repository, no files at all | Delete it, or put real code in it |
| 2 | **PRIS_2027** | No secrets found, but open shared data | Deploy broken, no description | Fix the deploy, add description/topics |
| 3 | **manus_portfolio** | Clean | Live and polished, no licence | Add description, topics, licence |
| 4 | **Networking-CRM-v.2** | Clean, well set up | Strong, but README links are dead | Fix the two old links |
| 5 | **FMCG-Brand-Intelligence-Dashboard** | Clean | Needs the improved files uploaded | Upload the four corrected files |

## 1. TalentPulseAI — highest priority

- Created 14 October 2026, **0 KB, zero files**, no description, no topics, no licence.
- An empty public repository is the first thing a recruiter can click and the worst thing
  they can find: it reads as abandoned or as a mistake.
- **Fix:** either delete it (Settings → scroll to the bottom → Delete this repository), or
  add the project properly — README, code, description, topics.

## 2. PRIS_2027 — biggest repo, two real problems

Good news: it is the most carefully built project of the set — MIT licence, `SECURITY.md`,
`CONTRIBUTING.md`, `.env.example` with blank values, `.gitignore`, Docker file, CI, 179 files.

Problems:

1. **The Pages deployment fails.** The workflow uploads a `./docs` folder that does not exist
   in the repository. Two runs, both failed (21 and 29 November). So the live link is dead,
   even though the code is fine. Fix: point the workflow at the real build output
   (`pnpm build:static` then upload that folder), or remove the workflow if it is not needed.
2. **Anyone on the internet can edit the data.** The README says it plainly: there is no
   sign-in and every visitor shares the same workspace, so any visitor can view, create,
   edit and delete records. That is fine as a demo, but it must not hold anything real.
   If it is ever pointed at a real database, it needs login, ownership checks on every
   record, and per-user access rules before it goes public.
3. **No description, no topics, no homepage link.** The repo page shows a blank header.
4. No Dependabot, so 64 production dependencies are never checked for known vulnerabilities.

## 3. manus_portfolio — the one employers will actually open

This is the live personal portfolio (https://atulprasad98.github.io/manus_portfolio/ — HTTP 200).
Technically it is in good shape: real page title and meta description, Open Graph and Twitter
cards, `robots.txt`, `sitemap.xml`, theme colour, Person structured data.

Gaps:

- **No licence.** Every other serious repo you have is MIT. Add the same `LICENSE` file.
- **No repository description or topics.** The GitHub page itself is bare even though the
  site is well presented.
- No homepage field set, so GitHub does not link to the live site from the repo.
- `package.json` is still named `atulfolio`.
- A developer debug script (`client/public/__manus__/debug-collector.js`) is served publicly.
  Harmless, but it does not need to ship in a portfolio.

## 4. Networking-CRM-v.2 — best maintained, two dead links

This is the strongest repo technically: CI workflow (passing), ESLint, HTML validation,
`SECURITY.md`, `AUDIT.md`, MIT licence, a real README with features, structure and setup steps.

The one visible flaw: **the README still points at the old repository name.**

- Live demo link `https://atulprasad98.github.io/Networking-CRM/` → **404** (the site is
  actually at `/Networking-CRM-v.2/`).
- Bug-report link `https://github.com/AtulPrasad98/Networking-CRM/issues` → redirects, i.e.
  the old name is gone.

Fix: two find-and-replace edits in `README.md`. Also worth noting the app asks the user to
paste an AI API key into the browser — confirm that key is stored locally only and never sent
anywhere except the AI provider, and say so in the README's privacy section (it mostly does).

## 5. FMCG-Brand-Intelligence-Dashboard — this one

Security was already reviewed and is clean. The improved `index.html`, `README.md`, `LICENSE`
and `favicon.svg` are ready in this chat and still need to be uploaded to GitHub.

## What is already good across all five

- **No secrets committed anywhere.** I cloned all three code repositories and searched every
  file for API keys, tokens, passwords, database URLs and private keys. The only matches were
  field names, UI labels and documentation warnings — no real credentials.
- **No `.env` file has ever been committed.** Both TypeScript projects ship `.env.example`
  with empty values only, and `.gitignore` covers the real files.
- **No analytics, no trackers, no third-party backends** in the two static dashboards.
- Two repositories have CI; three have an MIT licence; PRIS has a security policy.

## Three things that would lift every repo at once

1. Give every repo a one-line **description** and 5–8 **topics** (GitHub repo page → About →
   gear icon). This is what search and profile visitors see.
2. Turn on **Dependabot alerts** in Settings → Code security, for the two projects with
   dependencies. It is one toggle and then GitHub watches for you.
3. Add the standard **MIT `LICENSE`** file to `manus_portfolio` and to this dashboard, so all
   five projects match.
