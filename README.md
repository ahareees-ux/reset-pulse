# RESET Pulse

Pre-flight content evaluator for the RESET #OneMinuteReset campaign. Paste an asset, get a 0–100 score, a therapeutic-claims check, predicted Open Rate and CTR against channel benchmarks, and three ranked edits.

One codebase, two deployments.

## Prototype vs MVP

| | Prototype | MVP |
|---|---|---|
| Host | GitHub Pages | Vercel or Netlify |
| Scoring engine | Offline rubric in the browser | Live model behind a server endpoint |
| API key | None needed | `ANTHROPIC_API_KEY`, server-side only |
| Cost | Free | Fractions of a cent per asset |
| Proves | The workflow, the interface, the claims-guard concept | That the scoring is real and the unit economics hold |
| Badge shown | Offline rubric · prototype | Live scoring · MVP |

The same `index.html` runs both. On a `github.io` host it skips the network call and uses the offline rubric by design — no error, no missing key. On Vercel or Netlify it calls `/api/evaluate` and uses the live model, falling back to the rubric only if the endpoint fails.

Publish the prototype first. It gives you a permanent link for the deck and the report. Add the MVP when you want a judge to see the model actually reasoning.

## Files

```
index.html                     Pulse console — runs in both modes
orchestrator.html              Multichannel Orchestrator, linked from the footer
lib/evaluator.mjs              Prompt, model call, output validation
api/evaluate.js                Vercel endpoint
netlify/functions/evaluate.mjs Netlify endpoint
netlify.toml                   Netlify routing (/api/evaluate → the function)
.nojekyll                      Tells GitHub Pages to serve files as-is
```

## Publish the prototype on GitHub Pages

**Without the command line** — works from a phone or any browser:

1. github.com → **New repository** → name it `reset-pulse` → **Public** → Create.
2. On the empty repo page: **uploading an existing file**.
3. Drag in every file and folder from this project. Commit.
4. **Settings → Pages**. Source: *Deploy from a branch*. Branch: `main`, folder: `/ (root)`. Save.
5. Wait a minute, then open `https://YOUR-USERNAME.github.io/reset-pulse/`

**With git**, from the project folder:

```bash
git init
git add .
git commit -m "RESET Pulse — prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/reset-pulse.git
git push -u origin main
```

Then do step 4 above. Every later `git push` republishes automatically.

Note: never commit a `.env` file. `.gitignore` already blocks it.

## Deploy the MVP on Vercel

1. vercel.com → Add New → Project → import the same repo. No build settings to change.
2. Settings → Environment Variables:
   - `ANTHROPIC_API_KEY` = your key
   - `MODEL` = `claude-sonnet-5` (optional)
3. Deploy. `api/evaluate.js` is picked up automatically.

## Deploy the MVP on Netlify

1. netlify.com → Add new site → Import an existing project → same repo.
2. Build command: leave empty. Publish directory: `.`
3. Site configuration → Environment variables: add `ANTHROPIC_API_KEY`.
4. Deploy. `netlify.toml` routes `/api/evaluate` to the function.

## Run the MVP locally

```bash
npm i -g vercel
cp .env.example .env      # add your real key
vercel dev                # http://localhost:3000
```

## Before you demo

- Open the live URL on the actual presentation machine, on the actual network, the day before.
- Score one weak asset and one strong one so you know both states look right.
- If the venue wifi dies, the page still scores and the badge says honestly which engine ran.

## Limits worth stating out loud

- Predicted Open Rate and CTR are benchmark-anchored projections derived from the score, not observed campaign results. They recalibrate once real send data exists.
- No rate limiting in this build. Fine for a private demo link; add a password, Turnstile, or your host's rate-limit rules before sharing the MVP URL widely.
