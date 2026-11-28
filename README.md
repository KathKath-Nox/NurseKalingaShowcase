# NurseKalinga

**A study and duty companion for nurses preparing for the PNLE and the NCLEX-RN — built to work offline.**

*Kalinga* means "care" in Tagalog.

**Live app: [nurse-kalinga-public.vercel.app](https://nurse-kalinga-public.vercel.app)**

> This repository is a showcase of the project: it describes what the app does and how it is built. The source code is private.

## Why I built it

I met a 3rd year nurse student in the Philippines whose week looked like this: on duty from Monday to Wednesday, long shifts, and sometimes not even a phone signal at the hospital. And she told me that the 4th year will be fully on duty. So finding time to review is hard.

NurseKalinga is meant to fit into that kind of life. It installs on the phone like a regular app and keeps working without a signal, so she can answer a few questions during a break on duty, or review while commuting on a jeepney, a bus or the MRT — whenever there is a spare moment, not only when there is Wi-Fi.

## What it does

- **PNLE / NCLEX quiz** — practice questions by subject (Fundamentals, Maternal & Child, Pharmacology, Med-Surg, Community Health, Nursing Practice…), with a randomizer and a choice of how many questions to take. Each answer comes with its rationale.
- **Error bank** — questions answered wrong are saved so they can be reviewed again later.
- **Duty tools** — an IV drip rate calculator, an English ↔ Tagalog medical lexicon and quick DOH protocol references.
- **My courses** — lessons generated from your own notes, PDFs, Word files or photos of handouts, saved on the phone to reread offline.
- **AI assistant** — a nursing tutor (English, Tagalog or French) for explaining a concept or a clinical case. Needs a connection.
- **Daily streak** — a study streak to keep her coming back.

### Offline first

Everything except the AI features works without a network: the app is a PWA, questions and saved courses are stored on the device (IndexedDB), and progress syncs to the cloud automatically once the phone is back online.

## Question source

The practice questions come from [RNPedia](https://www.rnpedia.com).

## Built with

- React + Vite, Tailwind CSS, installable PWA
- IndexedDB (Dexie) for local, offline storage
- Neon (Postgres + Neon Auth + Data API) for accounts, sync and the admin view
- Gemini API for the assistant and course generation
- pdf.js, Mammoth and Tesseract.js to import PDFs, Word documents and images

## License

Copyright © NurseKalinga. All rights reserved. The source code is not publicly available.
