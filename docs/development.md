# Development guide

Tests, security, offline support, deployment and retraining the scanner. [Back to the README](../readme.md)

## Tests

```bash
npm test          # unit tests (Vitest)
npm run coverage  # unit tests with line coverage of services/, data/, lib/, cloudflare/
npm run lint      # type check
npm run build     # site in dist/
npm run e2e       # browser tests on the built site: Chrome desktop, Pixel 7, iPhone 15 (WebKit); no retries
npm run contrast  # Ledger colour check (python3)
npx vite-node scripts/eval_chat.ts   # chat results -> ml/reports/chat.json
npx vite-node scripts/eval_help.ts   # app-help questions -> ml/reports/help.json (with WRITE=1)
```

The unit tests cover the scanner's maths, feedback export, scan history, guest data and its deletion, chat answers with the real text model, app-help answers, calculator, globe data, written facts, colour contrast, security headers, routes against the Worker and sitemap, and that the About numbers match the reports. The browser tests open every address directly, check the 404 page, theme, offline notice, Your data, a real scan with the model, the globe without WebGL, axe on every screen in light and dark (0 serious or critical), and screenshots of five screens against committed baselines. GitHub Actions runs all of it on every push to `main`, plus Firefox in a second job, `npm audit` and a search for keys in the built files; JUnit results and coverage are uploaded as artifacts. CodeQL scans the code weekly and on every push.

## Security

- Content Security Policy with no inline scripts except one hashed theme script, `frame-ancestors 'none'`, HSTS, `nosniff`, Referrer-Policy, Permissions-Policy (camera and microphone for this site only) and CORP on every response (`cloudflare/headers.mjs`, tested in `tests/headers.test.ts`).
- Typed text is shown as text: chat replies are escaped before links are added; the contact form only builds a GitHub URL.
- Dependabot (weekly, grouped) and CodeQL are on. Report a vulnerability privately: see [SECURITY.md](../SECURITY.md).

## Offline support

| Feature | Without internet |
|---|---|
| First visit (about 56 MB is stored for later) | Needed |
| First scan (another 23 MB) | Needed once, then works offline |
| First voice question (another 41 MB) | Needed once, then works offline |
| Searching for a place (Open-Meteo, no key) | Globe cities and country names still work |
| Links to sources and video searches | Needed |

Everything else works offline after the first visit, and the app shows a notice saying so when the connection drops. Place searches send the name you type to Open-Meteo; the app sends nothing else. To install it, use your browser's "Install app" or "Add to Home Screen".

## Deployment

The live site is a static site on Cloudflare Workers (`nikshith-plastivize`). `npm run deploy` builds and publishes it and records the commit in the deployment message (`npx wrangler@4 deployments list --name nikshith-plastivize`); pushing to GitHub does not deploy. Details: [cloudflare/README.md](../cloudflare/README.md).

## Retrain the scanner

```bash
python3 -m venv ml/.venv && ml/.venv/bin/pip install -r ml/requirements.txt
ml/.venv/bin/python ml/download.py        # photos and models, with checksums
ml/.venv/bin/python ml/prepare.py         # splits
npx vite-node scripts/extract_features.ts
ml/.venv/bin/python ml/train.py           # add --feedback file.json to use answers from the app
npx vite-node scripts/check_outside.ts    # unrelated photos
```

On 20 December 2026 the whole scanner pipeline was run again from scratch (every file matched `ml/data_manifest.json`) and gave the same split, weights and results. Other scripts: `ml/build_geo.py` (globe data), `scripts/build_note_vectors.ts` (run after editing `data/notes.ts`).
