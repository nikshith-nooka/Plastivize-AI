# Features and screenshots

Every feature, where it runs, and screenshots of the main screens. [Back to the README](../readme.md)

<p align="center"><img src="banner.svg" alt="Plastivize: what is this plastic, and what can I do with it?" width="100%"></p>

## Screenshots

| Scanning a bottle (desktop, light) | Home (desktop, dark) |
|---|---|
| ![Scan result for a plastic bottle: probably PET, 94% sure, with recycling notes](screenshots/desktop-light-scan.webp) | ![Home screen in dark mode](screenshots/desktop-dark-home.webp) |

| Chat (phone, light) | Recycling guide (phone, dark) | When the scanner isn't sure |
|---|---|---|
| ![Chat answering a question about yogurt pots](screenshots/phone-light-chat.webp) | ![Recycling guide in dark mode](screenshots/phone-dark-guide.webp) | ![The scanner asks which of two types it is](screenshots/phone-scan-unsure.webp) |

## Features

| Feature | What you get | Where it runs |
|---|---|---|
| Scanner (`/scan`) | Likely type, recyclability, breakdown time, CO₂ note; "Probably ..." until you check the number | Browser (trained model) |
| Recycling guide (`/guide`) | Rules for each type, with notes for some countries | Browser (written rules) |
| Reuse ideas | Step-by-step guides per type | Browser (written guides) |
| Footprint calculator (`/calculator`) | Monthly kg of plastic from your bottles, bags and tubs | Browser (formula) |
| Globe (`/globe`) | Published plastic waste figures for a place you pick | Browser (bundled OECD and Our World in Data figures); place search via Open-Meteo |
| Chat (`/chat`) | Answers about plastic, recycling and this app; typed or spoken | Browser (MiniLM picks a written note; Whisper tiny for voice) |
| Eco-Points, badges, rewards | 10 points per scan, for fun, worth nothing outside the app | Browser (localStorage) |
| Your data (`/your-data`) | See, download or delete everything the app keeps | Browser |

## A scan, step by step

What happens when you scan a photo:

![Sequence of a scan: the photo is read in the browser, the app answers with a likely type or asks, you check the number on the item, and the answer is saved on the device](scan-flow.svg)

The "CO₂ saved" figure is an estimate: what recycling one typical item saves compared with landfill, from US EPA factors. The app adds it when you scan; it cannot know whether you recycled the item.

## AI map

| Feature | Kind | What runs | Online / offline |
|---|---|---|---|
| Scanner | **Ours** (trained here) on a **pretrained** encoder | DINOv2-small features + logistic regression trained by `ml/train.py` (`public/models/resin-head.json`) | Offline after the first scan (23 MB, once) |
| Chat answers | **Pretrained** + **rules** | all-MiniLM-L6-v2 picks the closest written note (`data/notes.ts`); fixed rules for greetings, navigation, local questions, facts, rules and guides; TF-IDF if the model can't load | Offline |
| Voice input | **Pretrained** | Whisper tiny (8-bit ONNX) through transformers.js | Offline after first use (41 MB, once) |
| Read aloud | Browser | `speechSynthesis`; a clear message when no voice is installed | Depends on the device |
| Guides, facts, reuse ideas, materials | **Rules** | Written notes with sources (`data/`) | Offline |
| Calculator, globe | **Rules** / published data | Formula with published item weights; OECD and Our World in Data figures | Offline (place search needs the internet) |
| Gemini or any large language model | Not used | - | - |

Every result in the app is labelled with its source: trained model, written notes or rules, formula, or published data.
