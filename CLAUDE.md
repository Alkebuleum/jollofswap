# JollofSwap — notes for AI assistants

## Deploying to production (jollofswap.com)

**Pushing `main` to `origin` does NOT deploy anything.** The live site is served by
GitHub Pages from the **`gh-pages`** branch, which is a `git subtree split` of the
committed `dist/` folder — a separate step. Forgetting it is a recurring mistake:
`main` looks done, tests pass, but the live site keeps serving whatever `dist/` was
last split to `gh-pages`, which can be several commits stale.

After any change to `src/` (or anything that affects the built output) that should
go live, run all of these, in order:

```bash
npm run build                                                  # rebuilds dist/
git add dist/ && git commit -m "Deploy: <what changed>"        # dist/ is tracked in git
git push origin main
git push origin $(git subtree split --prefix dist HEAD):gh-pages --force
```

Verify the deploy actually landed before telling the user it's live:

```bash
git fetch origin gh-pages
git log origin/gh-pages -1 --format="%H %cd %s" --date=iso
```

Its commit/date should match what you just pushed. If you only ran `git push origin
main`, `gh-pages` is untouched and the site is still stale — this is easy to miss
because `git push` succeeds either way with no error.

A small build badge (bottom-right corner of every page, `src/components/BuildBadge.tsx`)
shows the commit hash + build time baked into the currently-loaded bundle
(`vite.config.ts`'s `define`). Use it to confirm what's actually live matches what
you expect, rather than assuming a push deployed.

## Frontend-only vs backend

The ALKE bridge backend (`bridge.jollofswap.com`) lives in a separate repo. Changes
here should never touch backend routes/workers/contracts/db — see `ALKEBRIDGE.md`
for the bridge's frontend/backend contract.

## Alke Network activity log

Major milestones of this repo's network-related work go to the central **Alke Network activity log** (Firestore
`network_log`, project `amid-7592b`). Kedo and other AIs read it to see each week's activity — network, dev, team,
foundation, community — and pick from it for updates and emails. When something major here becomes real (deployed,
released, a contract deployed, a decision made), log it once, as project `jollofswap`:

```
node <alke-app>/tools/network-log.mjs add \
  --area dev --project jollofswap --status live \
  --title "One plain line" --summary "1-3 plain sentences: what changed for people." [--public]
```

- **Catch up first:** when you start working in this repo (or when asked to check the log), run
  `node <alke-app>/tools/network-log.mjs list --project jollofswap --days 60` and compare it with `git log` since the last entry.
  If major milestones are missing, list them for the person in one short message and log only the ones they
  approve. Nothing missing → say nothing.
- Major only: not small fixes, refactors, tests or work in progress.
- `--area`: network · dev · team · foundation · community. `--status`: live · in_development · planned · done.
- `--public` only when the community may read it (Kedo may use it in emails); without it, it stays team only.
- Plain words. No personal data (members' names, emails, wallet addresses, IDs), keys, ALKE amounts or price talk;
  the command refuses most of these. `--dry` checks an entry without saving it.
- Tell the person you're working with what you logged; unsure whether it's major or public? Ask them first.
- This week so far: `node <alke-app>/tools/network-log.mjs list --days 7`. Full rules: `<alke-app>/tools/NETWORK_LOG.md` (`<alke-app>` = your local copy of the ALKE app repo,
  Alkebuleum/alke-app; its path on this machine is in your personal instructions).
