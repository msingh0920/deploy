# deploy — Shipping the Atlas dashboard

Deployment config for the [`atlas`](https://github.com/msingh0920/atlas)
mission-control dashboard. It's a single static `index.html`, so any static
host works — Netlify is the wired-up default.

## Option A — Netlify UI (recommended, auto-deploys on push)

1. Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import
   an existing project**.
2. Pick the `msingh0920/atlas` repo.
3. Leave the build command empty, set publish directory to `.` (or copy
   `netlify.toml` from this repo into `atlas`).
4. Deploy. Every push to `atlas` now redeploys automatically.

## Option B — Netlify CLI (one-off)

```sh
npm i -g netlify-cli
git clone https://github.com/msingh0920/atlas && cd atlas
netlify deploy --prod --dir=.
```

## Option C — ask Atlas

The Claude brain ([`AtlasClaude`](https://github.com/msingh0920/AtlasClaude))
has a Netlify connector — in any Atlas session, just say
"deploy the dashboard" and approve the deploy.

## The three-repo system

| Repo          | Role      |
|---------------|-----------|
| `atlas`       | The face — mission-control dashboard |
| `AtlasClaude` | The brain — Claude persona + skills  |
| `deploy`      | The ship — this repo                 |
