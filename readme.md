# Plastivize

Take a photo of a plastic item, see what it is probably made of, and learn how to recycle or reuse it, in your browser, with no sign-up and no server.

[Live site](https://plastivize.nikshith.cv) · [![CI](https://github.com/nikshith-nooka/Plastivize-AI/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nikshith-nooka/Plastivize-AI/actions/workflows/ci.yml) · [![CodeQL](https://github.com/nikshith-nooka/Plastivize-AI/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/nikshith-nooka/Plastivize-AI/actions/workflows/codeql.yml) · [MIT licence](LICENSE)

It is for people who want to sort plastic better at home, and for learning. Treat a scan as a first guess: on photos from outside its training set the scanner got **12 of 24** right.

![Scan result for a plastic bottle: probably PET, 94% sure, with recycling notes](docs/screenshots/desktop-light-scan.webp)

More screenshots are in [docs/features.md](docs/features.md#screenshots).

## What it does

- **Names the plastic.** A small image model in your browser suggests one of six resin types; you confirm it with the number in the recycling triangle, or pick it yourself when the model isn't sure.
- **Says what to do with it.** Recycling rules per type (with notes for some countries), reuse ideas with step-by-step guides, and a chat that answers from written notes.
- **Keeps everything on your device.** Photos are never uploaded, there are no accounts, and after the first visit it works offline.
- **Answers questions.** A chat answers about plastic, recycling and the app from written notes, typed or spoken.
- **Puts numbers on it.** A footprint calculator estimates your monthly plastic, and a globe shows published plastic waste figures for a place you pick.

The full feature table, with where each part runs, is in [docs/features.md](docs/features.md#features).

## How it works

```mermaid
flowchart LR
  subgraph CF[Cloudflare Worker nikshith-plastivize]
    W[worker.js: static files, security headers, 404 for unknown paths, joins files over 25 MiB]
  end
  subgraph B[Your browser]
    UI[React screens] --> SC[Scanner: DINOv2-small int8 + logistic head]
    UI --> CH[Chat: rules + MiniLM note matching]
    UI --> VO[Voice: Whisper tiny int8]
    UI --> GU[Guides, facts, calculator: data/]
    UI --> GL[Globe: bundled OECD / OWID data]
    SC --> ST[(localStorage: points, history<br/>IndexedDB: scan answers)]
    SW[Service worker: app shell and models cached]
  end
  W -- HTML, JS, models --> B
  GL -- typed place name only --> OM[Open-Meteo geocoding]
```

| Part | Where | What it uses |
|---|---|---|
| Screens | `App.tsx`, `components/` | React 19, TypeScript, Vite 6, Tailwind CSS 3 (Ledger theme, IBM Plex), Recharts, react-globe.gl |
| Scanner | `services/classifier.ts`, `public/models/` | DINOv2-small features and a logistic regression head trained by `ml/train.py`, run with transformers.js (ONNX Runtime Web) |
| Chat and voice | `services/chat.ts`, `services/textModel.ts`, `services/speech.ts`, `data/notes.ts` | Fixed rules, all-MiniLM-L6-v2 to pick the closest written note, Whisper tiny for voice input |
| Storage | `services/db.ts`, `contexts/` | localStorage for points and history, and one IndexedDB table (`scans`) through Dexie |
| Offline | `vite.config.ts` | A service worker built by vite-plugin-pwa |
| Training | `ml/`, `scripts/` | Python and scikit-learn, run by hand |
| Hosting | `cloudflare/` | Static files on Cloudflare Workers. There is no API; the Worker answers `/api/*` with 404 |

No Gemini or other large language model is used. Every result in the app is labelled with its source: trained model, written notes or rules, formula, or published data.

What runs for each feature, whether it needs the internet, and a step-by-step picture of a scan are in [docs/features.md](docs/features.md#a-scan-step-by-step).

## Results

| | Result | File |
|---|---|---|
| Scanner, 336 test photos from the training source | 90.5% right, macro-F1 0.911 | [`ml/reports/metrics.json`](ml/reports/metrics.json) |
| Baseline: colour histogram + logistic regression, same photos | 47.0% right, macro-F1 0.467 | [`ml/reports/metrics.json`](ml/reports/metrics.json) |
| Baseline: always the most common type, same photos | 22.3% right, macro-F1 0.061 | [`ml/reports/metrics.json`](ml/reports/metrics.json) |
| Scanner, 24 unrelated photos | **12 of 24 right** | [`ml/reports/outside.json`](ml/reports/outside.json) |
| Chat, 32 new questions | 68.8% right, 84.4% in the first three | [`ml/reports/chat.json`](ml/reports/chat.json) |
| Chat, 10 off-topic questions | 8 refused | [`ml/reports/chat.json`](ml/reports/chat.json) |
| Chat, 20 questions about the app / 10 written later | 20 of 20 / 6 of 10 right | [`ml/reports/help.json`](ml/reports/help.json) |

`tests/about.test.ts` checks that the app's About page and this table match the reports. The scanner's numbers were reproduced on 21 December 2026 by running `ml/train.py` again on the stored features (same accuracy, F1 and baselines). Full details: [scanner card](MODEL_CARD_RESIN.md), [chat card](MODEL_CARD_CHAT.md), [DATASET.md](DATASET.md).

## Run it locally

You need Node 22.12 or newer. No environment variables or keys are needed, and there is no Docker setup: there is nothing to run but static files.

```bash
git clone https://github.com/nikshith-nooka/Plastivize-AI.git
cd Plastivize-AI
npm install
npm run dev      # http://localhost:3000 (this computer only; add -- --host for a phone)
```

| Command | What it does |
|---|---|
| `npm test` | Unit tests (Vitest) |
| `npm run lint` | Type check |
| `npm run build` | Site in `dist/` |
| `npm run e2e` | Browser tests on the built site (Playwright) |

What the tests cover, security headers, offline support, deployment and retraining the scanner are in the [development guide](docs/development.md).

## Project layout

```text
App.tsx, components/   Screens
services/, data/       Scanner, chat, voice, calculator, globe data and the written notes
contexts/, hooks/      Points, language, chat state
public/                Models, globe data, pictures, video
tests/, e2e/           Vitest unit tests, Playwright browser tests (axe, visual)
ml/, scripts/          Training and evaluation, run by hand
cloudflare/            Prepares and serves the site on Cloudflare, security headers
docs/                  Diagrams and screenshots
```

Every screen has its own URL; unknown addresses such as `/admin` get a not-found page with status 404.

## Data and licences

Photos for training: PlasticWaste-DB by Suprove Chandra Sarkar, Jannatul Jeor Bushra and MD Siyam Hossain (CC BY 4.0). Plastic waste data: OECD Global Plastics Outlook and Our World in Data (CC BY 4.0), Natural Earth (public domain). Models: DINOv2 (Meta), all-MiniLM-L6-v2 (sentence-transformers) and Whisper tiny (OpenAI), all Apache-2.0. Place search: Open-Meteo (CC BY 4.0, with GeoNames data; the free service is for non-commercial use). Globe images: three-globe, NASA imagery. Video: Pexels 8061320. All sources are in [DATASET.md](DATASET.md) and `data/sources.ts`.

The code is under the [MIT licence](LICENSE); data and model licences are listed in [DATASET.md](DATASET.md). If you use Plastivize, please cite it with [CITATION.cff](CITATION.cff).

## Limitations

- A photo can't prove what an item is made of. The number on the item decides.
- The scanner knows six plastic types, not type 7, glass or metal.
- Recycling rules are general. It doesn't know your council's rules, recycling centres or collection days.
- Menus come in 12 languages, but guides, facts and chat answers are in English.
- Globe charts are mostly for a world region, and the newest figures are from 2019.
- Points and history stay in one browser; there is no sync between devices.
- The camera and microphone have not been tested on a real phone.

## Roadmap

- Training photos from more sources, mainly bags and tubs, where the scanner is weakest.
- A "not plastic" answer: today every photo gets a plastic type or a question.
- Guides and chat answers in the other menu languages.
- Test the camera and voice input on real phones.

## Team

- **Namburi Rishika**: Founder and Product Lead
- **Nooka Nikshith**: Lead AI Engineer and System Architect

## Licence

[MIT](LICENSE)
