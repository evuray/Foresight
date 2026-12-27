# Foresight

**AI-assisted prototype developed during the PromptHack 05 hackathon for the Viran challenge.**

Built by [@Broin5](https://github.com/Broin5) and [@evuray](https://github.com/evuray) as equal contributors.

Foresight helps procurement analysts spot potential purchases before a public tender appears. It groups related passages from public documents into cases so an analyst can review the buyer, the likely purchase, the estimated timing and the original evidence together.

## How it works

1. **Read the documents.** Import procurement notices, contracts, project plans or spreadsheets. Foresight extracts buyers, dates and project references.
2. **Find early signals.** Multilingual rules flag clues such as expiring contracts, market consultations and items budgeted separately from a construction project.
3. **Group and rank cases.** Foresight links related signals across documents. Analysts can review the source passages, request an optional AI assessment and record the outcome.

## Results from the demo

**Mankala school, Finland.** A renovation plan listed furniture and ICT under a separate budget. Foresight flagged both for review. The earliest project briefing in the sample preceded the renovation tender by 432 days. The separate purchases remain leads.

**Satellite services, Norway.** Five signals in a market consultation pointed to the same upcoming procurement. Foresight grouped them into one case and kept the source passages available for review.

[Methods and historical results](WRITEUP.md) · [Demo documents](demo_docs/manifest.json)

## Run locally

Install Python and download or clone the repository. The launchers install the dependencies and open the Streamlit app.

- **macOS or Linux** — Run `sh start.command` from the project folder.
- **Windows** — Double-click `start.bat`.

The demo opens without an API key. Start in **Cases** and select a case to inspect its evidence.

For optional live AI features, copy `.env.example` to `.env`, set `OPENROUTER_API_KEY` and restart the app. Live requests send selected content to OpenRouter and may incur charges.
