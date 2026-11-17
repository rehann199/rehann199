<div align="center">

# Rehan Illahi

### Full-Stack Software Developer
**Mobile · Android TV · Web · SaaS · AI & Data · Business Systems**

I design and build complete software products: Flutter apps on Google Play, Android TV experiences, full-stack web platforms, AI-enabled tools and internal business systems.

[![Portfolio](https://img.shields.io/badge/Portfolio-rehan--illahi.vercel.app-0A66C2?style=for-the-badge&logo=vercel&logoColor=white)](https://rehan-illahi.vercel.app/)
[![All Repositories](https://img.shields.io/badge/GitHub-All%20Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rehann199?tab=repositories)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mrehanilahi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mrehanilahi)
[![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-Rehan%20Ilahi-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/33178831/rehan-ilahi)

</div>

---

## About

I build software across the full product lifecycle: architecture and UI, development, integrations, testing and release. My public work covers:

- **Full-stack web applications** and SaaS-style products
- **Flutter mobile apps**, several of them live on Google Play
- **Android TV apps** with D-pad focus navigation and remote-first interaction
- **AI-powered applications**: retrieval-augmented assistants, NLP pipelines and ML-based estimation
- **Custom business software**: ledgers, dashboards and operations tools
- **Backends and APIs** on FastAPI, Express, Django, Cloudflare Workers and Firebase
- **App growth**: store-listing optimisation (ASO), localisation and launch campaigns, run regularly on our own apps
- **Product sales**: our own apps and games are available to buy or license (see [Products for Sale](#products-for-sale))

Every project below that has a showcase repository links to it, with a README, screenshots and architecture notes.

## What I Build

| | |
|---|---|
| **Web & SaaS** | Full-stack applications, marketing and company sites, admin consoles, dashboards, REST APIs, payment flows (Stripe Checkout) |
| **Mobile & TV** | Flutter apps for Android and iOS, Android TV and Fire TV builds, native Kotlin and Swift bridges, in-app purchases |
| **AI & Data** | LLM-assisted learning tools, retrieval-augmented assistants, OCR and NLP classification, analytics and data-visualisation dashboards |
| **Business Software** | Accounting and ledger systems, ticketing and booking platforms, fleet and delivery dashboards, Excel-to-database migrations |
| **MVP & Product Engineering** | Prototypes through to store-published products, Firebase / Supabase / Cloudflare integration, authentication, subscriptions |
| **App Marketing** | App Store Optimisation (ASO), localisation, launch and update campaigns, paid-install campaigns, attribution and reporting, practised on our own published apps |
| **Product Sales** | Our own apps and games, including ones with 10K to 50K+ downloads, are available to acquire or license |

---

## Featured Work

### Kalendra: AI scheduling assistant
Kalendra is a calendar assistant that lets people view, create and adjust events through conversation. It is built as **two distinct projects**:

| Project | What it is | Stack | Links |
|---|---|---|---|
| **Kalendra AI** (the app) | Cross-platform calendar client: unified Google and Outlook accounts, day / week / month / schedule views, overlap-aware layout, and an in-app assistant that proposes actions the user confirms before anything is written. | Flutter · Dart · Firebase Auth · OAuth calendar connect | [Source](https://github.com/rehann199/kalendra-ai) · [Google Play](https://play.google.com/store/apps/details?id=com.calendai.calendai) |
| **Kalendra Website** | Public landing and early-access site with a waitlist form, hand-built SVG / CSS / GSAP animation and in-page legal notices. | React · Vite · GSAP · EmailJS · Netlify | [Source](https://github.com/rehann199/kalendra-website) · [Live site](https://getkalendra.com/) |

**Engineering:** streamed assistant turns with a hard confirmation boundary before destructive actions, centralised OAuth token refresh across multiple accounts, partial vs. full overlap conflict layout, and widget tests around conflicts and confirmations.

### Hearthboard: split-flap social board
A social app for very short messages: friends see posts in-app and on a split-flap-styled home-screen widget. An Android TV companion pairs by QR for ambient display *(engineering build, not publicly released)*.

- **Stack:** Flutter · Dart · Kotlin · Swift · Firebase · Play Billing · StoreKit · Cloudinary
- **Engineering:** native home-screen widgets rendered from off-screen Flutter layouts, Firestore-backed social graph (friends, blocks, reactions), tiered subscriptions, push notifications via serverless handler
- [Source](https://github.com/rehann199/hearthboard) · [Google Play](https://play.google.com/store/apps/details?id=com.hearthboard.hearthboard)

### Al Noor: construction ledger ERP
A web ledger for a construction company that replaces an Excel workbook: a Main Ledger of payments and receipts with Head, Item, Merchant and Account drill-downs showing billed, paid and due.

- **Stack:** React · Vite · Tailwind · Cloudflare Workers · Hono · Drizzle · D1 (SQLite)
- **Engineering:** integer-minor-unit money handling, derived due amounts rolled up across sub-ledgers, JWT sign-in with a read-only role, audit log, and a verified Python Excel-import pipeline
- [Source](https://github.com/rehann199/al-noor) · [Live app](https://app-eight-brown-88.vercel.app/login)

### AI-LMS: learning platform with grounded AI tools
A learning management system where instructors and students get AI tools grounded in the course's own material: quizzes, assignments, summaries, flashcards, practice questions and lecture chat.

- **Stack:** Next.js · React · TypeScript · FastAPI · LangGraph · Supabase (Postgres + pgvector) · Llama models
- **Engineering:** generate-verify-regenerate LangGraph pipelines with instructor feedback, hybrid keyword + vector retrieval scoped to selected documents, LoRA fine-tuned verifier model
- [Source](https://github.com/rehann199/ai-lms)

---

## Selected Projects

| Project | What it does | Stack / Platform | Links |
|---|---|---|---|
| **Price-Matic** | Mobile appliance marketplace: compare new appliances, trade used ones with seller chat, get an ML price estimate. | React Native · Expo · Supabase · FastAPI · scikit-learn | [Source](https://github.com/rehann199/price-matic) |
| **Research-Assistant-X** | AI research-paper recommender with a trends dashboard, retrieval-augmented assistant and citation-graph explorer. | Python · Streamlit · Prefect · PostgreSQL · Milvus · Dgraph · Gemini | [Source](https://github.com/rehann199/research-assistant-x) |
| **Event-Nest** | Event ticket booking: search events, pay with Stripe Checkout, receive QR e-tickets; organiser tools and sales analytics. | React · Express · MongoDB · Stripe · Tailwind | [Source](https://github.com/rehann199/event-nest) |
| **HIK Textiles** | Responsive company website for a yarn manufacturer: video hero, product and services pages, and a validated contact form that sends without a backend. | React · React Router · Tailwind CSS · EmailJS | [Source](https://github.com/rehann199/hik-textiles) · [Live site](https://hiktextiles.com/) |
| **AGRO-SCAN** | Crop-health scanning from a canopy photo: colour-health score, stress heatmap and rule-based next steps. | FastAPI · SQLite · Pillow · NumPy · Chart.js | [Source](https://github.com/rehann199/agro-scan) |
| **Docu-Scan** | Legal document classification and search: OCR intake, NLP tagging by case type and urgency, full-text search. | FastAPI · spaCy · Tesseract · Elasticsearch · Docker Compose | [Source](https://github.com/rehann199/docu-scan) |
| **Code-Spark** | Gamified coding-practice platform with a browser editor, XP, streaks and leaderboard. | Django · DRF · Celery · Redis · Judge0 | [Source](https://github.com/rehann199/code-spark) |
| **FinFlow** | Finance analytics dashboard for transaction monitoring and fraud detection, built around a Kafka / Spark / PostgreSQL streaming design. The included demo runs on generated sample data. | Python · Streamlit · Kafka · PySpark · PostgreSQL · scikit-learn | [Source](https://github.com/rehann199/fin-flow) |
| **Fleet-Track** | Courier and fleet dashboard concept: map, deliveries, vehicles, drivers and analytics in one interface. | JavaScript · Leaflet · Chart.js · Express · Socket.IO | [Source](https://github.com/rehann199/fleet-track) |
| **Edul-Insights** | Academic analytics dashboard surfacing at-risk students, performance trends and suggested interventions. | Python · Dash · Plotly · pandas · scikit-learn | [Source](https://github.com/rehann199/edul-insights) |
| **Mood Screen** | Ambient video app that turns a phone or Android TV into a calm display, with weather-matched scenes, clock overlay and dimming. | Flutter · Riverpod · Kotlin · Android TV & phone | [Source](https://github.com/rehann199/mood-screen) |
| **Vizboard** | Interactive dashboard showcasing 15 chart types on synthetic data with a dark theme | Python · Streamlit · Plotly · Folium · WordCloud | [Source](https://github.com/rehann199/modern-dashboard) |
| **AI Metrics Visualizer** | Streamlit dashboard showcasing AI model metrics with animated counters, dual-axis trends and model comparison. | Python · Streamlit · Plotly · Pandas · NumPy | [Source](https://github.com/rehann199/ai-metrics-visualizer) |
| **AI Voice Assistant** | Local clinic dashboard where staff query patients and appointments with typed or voice commands. | Python · FastAPI · SQLite · NLTK · Bootstrap 5 | [Source](https://github.com/rehann199/ai-voice-assistant) |
| **ChatbotX** | Prototype education-support assistant: responsive landing page and real-time chat UI with quick replies. | React · TypeScript · Material UI · Redux Toolkit · Socket.IO | [Source](https://github.com/rehann199/chatbotx) |
| **Future Watch** | Company website of a small app studio: 16-app catalogue, per-app privacy policies and a private admin area | React 18 · TypeScript · Vite · Tailwind CSS · Netlify Edge Functions | [Live site](https://futurewatch.co) · [Source](https://github.com/rehann199/future-watch) |
| **FW Global** | Company website and private operations console for FW Global LLC, driven by a live product registry | React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui | [Live site](https://fwglobal.co) · [Source](https://github.com/rehann199/fw-global) |

[**View all projects →**](https://github.com/rehann199?tab=repositories) · [**Full portfolio →**](https://rehan-illahi.vercel.app/)

---

## Products for Sale

**Our products are for sale.** As well as building for clients, Future Watch also deals in product sales: every app and game in the [catalogue below](#product-catalogue) (36 in all) can be **acquired outright or licensed for your own business**. Client work and portfolio demo builds are not part of the sale.

The apps with the most reach (Google Play downloads, as shown on each listing):

| App | What it is | Platform | Downloads | Links |
|---|---|---|---|---|
| **Animal Ringtones** | Animal and bird sound library and ringtone app with offline downloads, recordings and community feed. | Android · iOS | **50K+** | [Google Play](https://play.google.com/store/apps/details?id=com.animalringtones.sounds.ringtone) · [App Store](https://apps.apple.com/us/app/animal-ringtone-sounds-tones/id6786746363) · [Source](https://github.com/rehann199/animal-ringtone) |
| **2D Turbo Racing** | Top-down 2D arcade racing game for Android, iOS and Android TV with garage, store and cloud-synced progress. | Android · iOS · Android TV | **10K+** | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.turborg2d.racing) · [App Store](https://apps.apple.com/pk/app/turbo-racing-arcade-car-game/id6764758733) · [Source](https://github.com/rehann199/2d-turbo-racing) |
| **Speaker Cleaner** | Android utility that plays synthesized tone sequences through the loudspeaker, plus a speaker test. | Android | **10K+** | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.speakercleaner) · [Source](https://github.com/rehann199/speaker-cleaner) |
| **Volume Booster** | Android and iOS audio-tuning app with boost dial, 10-band equalizer, 20 presets and a built-in music player. | Android · iOS | **10K+** | [Google Play](https://play.google.com/store/apps/details?id=com.volume.soundbooster) · [App Store](https://apps.apple.com/us/app/volume-booster-sound-equalizer/id6786739677) · [Source](https://github.com/rehann199/volume-booster) |
| **Resetta** | Illustrated burnout self-tracker: 12-question baseline, 3 daily questions, smoothed score and Recovery Mode. | Android · iOS | **5K+** | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.resetta) · [App Store](https://apps.apple.com/pk/app/resetta/id6785867348) · [Source](https://github.com/rehann199/resetta) |
| **Tranquil** | Ambient video-and-sound app on five platforms (Mobile, Android TV, Fire TV, Apple TV) from three codebases. | Android · iOS · Android TV · Fire TV · Apple TV | **5K+** | [Google Play](https://play.google.com/store/apps/details?id=com.tranquil.androidtv) · [App Store](https://apps.apple.com/pk/app/tranquil-sleep-relax/id6772150691) · [Source](https://github.com/rehann199/tranquil) |

**Interested?** [Contact us about buying](https://futurewatch.co/contact?type=product) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co) and say which product and whether you want to buy or license it.

---

## Product Catalogue

Every product below is a Future Watch product and is **available to buy or license**. Store links are the ones published on [futurewatch.co](https://futurewatch.co). Download counts are Google Play's, shown for apps with 5K+ downloads.

### On the stores (27)

| App | What it is | Platform | Downloads | Links |
|---|---|---|---|---|
| **Animal Ringtones** | Animal and bird sound library and ringtone app with offline downloads, recordings and community feed. | Android · iOS | 50K+ | [Google Play](https://play.google.com/store/apps/details?id=com.animalringtones.sounds.ringtone) · [App Store](https://apps.apple.com/us/app/animal-ringtone-sounds-tones/id6786746363) · [Source](https://github.com/rehann199/animal-ringtone) |
| **2D Turbo Racing** | Top-down 2D arcade racing game for Android, iOS and Android TV with garage, store and cloud-synced progress. | Android · iOS · Android TV | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.turborg2d.racing) · [App Store](https://apps.apple.com/pk/app/turbo-racing-arcade-car-game/id6764758733) · [Source](https://github.com/rehann199/2d-turbo-racing) |
| **Speaker Cleaner** | Android utility that plays synthesized tone sequences through the loudspeaker, plus a speaker test. | Android | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.speakercleaner) · [Source](https://github.com/rehann199/speaker-cleaner) |
| **Volume Booster** | Android and iOS audio-tuning app with boost dial, 10-band equalizer, 20 presets and a built-in music player. | Android · iOS | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=com.volume.soundbooster) · [App Store](https://apps.apple.com/us/app/volume-booster-sound-equalizer/id6786739677) · [Source](https://github.com/rehann199/volume-booster) |
| **Resetta** | Illustrated burnout self-tracker: 12-question baseline, 3 daily questions, smoothed score and Recovery Mode. | Android · iOS | 5K+ | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.resetta) · [App Store](https://apps.apple.com/pk/app/resetta/id6785867348) · [Source](https://github.com/rehann199/resetta) |
| **Tranquil** | Ambient video-and-sound app on five platforms (Mobile, Android TV, Fire TV, Apple TV) from three codebases. | Android · iOS · Android TV · Fire TV · Apple TV | 5K+ | [Google Play](https://play.google.com/store/apps/details?id=com.tranquil.androidtv) · [App Store](https://apps.apple.com/pk/app/tranquil-sleep-relax/id6772150691) · [Source](https://github.com/rehann199/tranquil) |
| **Directions** | Solve arrow puzzles, escape tricky paths, and master challenging direction games | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.arrow_escape) |
| **DocReader Pro** | Mobile document reader, scanner and PDF toolbox with on-device OCR, merge, split, compress and convert. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.docreader.pro) · [App Store](https://apps.apple.com/us/app/docreader-pro-pdf-doc-view/id6786748623) · [Source](https://github.com/rehann199/doc-reader) |
| **Fluentta AI** | English-learning Flutter app: bundled CEFR lessons and roleplay plus AI chat and pronunciation checks | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.fluenta) · [Source](https://github.com/rehann199/fluentta-ai) |
| **Footprint** | Know your carbon footprint in 60 seconds, then track it and cut it. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.carbonfootprint) |
| **Hangman TV** | Word-guessing game with a touch Mobile app and a remote-driven Android TV app sharing one design | Android · Android TV | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.hangman) · [Source](https://github.com/rehann199/hangman) |
| **Heads Up To Go** | Remote-controlled charades party game for Android TV with timed turns and D-pad scoring | Android TV | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.headsuptogo) · [Source](https://github.com/rehann199/heads-up-to-go) |
| **Hearthboard** | A split-flap social board for very short messages, in the feed and on your home screen. | Android · iOS (same codebase) · Android TV (unreleased) | — | [Google Play](https://play.google.com/store/apps/details?id=com.hearthboard.hearthboard) · [Source](https://github.com/rehann199/hearthboard) |
| **Kalendra AI** | A calendar assistant that unifies Google and Outlook calendars and proposes changes you confirm. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.calendai.calendai) · [App Store](https://apps.apple.com/pk/app/kalendra-ai-calendar-assistant/id6754331667) · [Source](https://github.com/rehann199/kalendra-ai) |
| **LedgerWise** | Minimal expense tracker: quick entry, monthly goal, analytics, CSV/PDF export, optional cloud sync | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.ledgerwise.app) · [App Store](https://apps.apple.com/pk/app/ledger-wise/id6756644842) · [Source](https://github.com/rehann199/ledgerwise) |
| **Loan EMI** | Android loan calculator and tracker with amortization, prepayment, comparison tools and 15 languages | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.emicalculator) · [Source](https://github.com/rehann199/loan-emi) |
| **Minesweeper** | Classic Minesweeper across four platforms: Flutter mobile, Android TV, and native SwiftUI Apple TV | Android · iOS · Android TV · Apple TV | — | [App Store](https://apps.apple.com/pk/app/minesweeper-puzzle-game/id6766427737) · [Source](https://github.com/rehann199/minesweeper) |
| **Pulse** | Local-first Flutter app for daily work-stress self-reflection with a smoothed score and drivers | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=app.pulse.daily) · [App Store](https://apps.apple.com/pk/app/pulse-burnout-stress-check/id6770918012) · [Source](https://github.com/rehann199/pulse-burnout) |
| **PulseBP** | Local-first Android log for blood pressure and wellness metrics with trends, reminders and PDF/CSV reports | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.pulsebp) · [Source](https://github.com/rehann199/pulsebp) |
| **QuietFan** | Android fan and appliance sound player: 31 looping sounds, sleep timer with fade-out, offline cache | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.fansounds) · [Source](https://github.com/rehann199/quietfan) |
| **SecureLock** | Lock apps with pattern, PIN or fingerprint. Hide photos & videos in a vault. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.applocker) |
| **Sleep Sounds** | Android ambient-audio player: 24 looping sounds in six categories with sleep timer and offline cache. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.sleepsounds) · [Source](https://github.com/rehann199/sleep-sounds) |
| **Slim Track** | Local-first weight and BMI tracker built around unit-consistent, unrounded calculations. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.slimtrack) · [App Store](https://apps.apple.com/pk/app/slim-track-weight-loss-bmi/id6781175781) · [Source](https://github.com/rehann199/slim-track) |
| **Smart Transfer** | Android phone-to-phone file transfer over local Wi-Fi with QR/code pairing and a Phone Clone mode. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.smarttransfer) · [Source](https://github.com/rehann199/smart-transfer) |
| **World of Words** | Find hidden words, solve puzzles and enjoy relaxing word search games. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.wordverse) |
| **Would You Rather TV** | Pass-the-remote Android TV party game: players vote on two-option questions and the majority scores. | Android TV | — | [Google Play](https://play.google.com/store/apps/details?id=com.wouldyourather.would_you_rather_tv) · [Source](https://github.com/rehann199/would-you-rather) |
| **Yogalates** | Yogalates brings together Pilates, yoga and Yogalates in one simple app. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.yoglates.yogalates_female_workout) |

### Live websites (1)

| App | What it is | Platform | Links |
|---|---|---|---|
| **Kalendra Website** | The public site and early-access waitlist for Kalendra, built with hand-made motion. | Desktop web · Mobile web | [Live site](https://getkalendra.com/) · [Source](https://github.com/rehann199/kalendra-website) |

### Coming soon (4)

| App | What it is | Platform | Links |
|---|---|---|---|
| **Air Art** | Edit photos and create beautiful pictures with an easy photo editor | Android · iOS | — |
| **Bruh Box** | Fart, burp, scream & siren prank sounds. Record your own and share to chats. | Android | — |
| **Draw Music** | Draw any line or shape and hear it play as music. Save, edit and export songs. | Android · iOS | — |
| **Smart Stud Finder & Detector** | Find metal objects with a smart stud finder, wall scanner and metal detector | Android | — |

### Not yet released (4)

| App | What it is | Platform | Links |
|---|---|---|---|
| **2D Mario** | Pirate-themed 2D platformer for desktop with world map, three levels, coins, stomping and menus. | Desktop | [Source](https://github.com/rehann199/2d-mario) |
| **Mood Screen** | Ambient looping-video app turning a phone or Android TV into a calm weather-matched display | Android TV · Android | [Source](https://github.com/rehann199/mood-screen) |
| **Truth or Lie TV** | Android TV party game: vote Truth or Lie on statements with the remote D-pad before a timer runs out. | Android TV | [Source](https://github.com/rehann199/truth-or-lie) |
| **World Clock TV** | Android TV world clock: remote-driven grid of live city clocks with a ~48,000-place searchable database. | Android TV | [Source](https://github.com/rehann199/world-clock) |

---

## Technology Stack

Technologies below are the ones used across the projects above.

**Languages**
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)

**Frontend & Mobile**
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Backend & APIs**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-404040?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**Data & Cloud**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

**AI & Data Science**
![LangGraph](https://img.shields.io/badge/LangChain%20%2F%20LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

---

## Available for Software Projects

I take on complete software products as well as focused development engagements, from MVPs and mobile apps to web platforms, AI-enabled tools and internal business systems.

Project types my portfolio supports:

- Flutter apps for Android and iOS, including Android TV versions
- Full-stack web applications and company or product websites
- Dashboards, admin consoles and data-visualisation tools
- AI-assisted features such as retrieval-augmented assistants and document processing
- Business and accounting software, including migration from spreadsheets
- Enhancing or extending an existing app, plus Firebase, Supabase, Stripe and API integrations
- App marketing: store-listing optimisation (ASO), localisation and launch or paid-install campaigns
- **Buying one of our products**: every app and game in the [catalogue](#product-catalogue) is for sale or licence

<div align="center">

[![View Portfolio](https://img.shields.io/badge/View%20Portfolio-0A66C2?style=for-the-badge&logo=vercel&logoColor=white)](https://rehan-illahi.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-rehann199-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rehann199)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mrehanilahi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mrehanilahi)
[![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-Rehan%20Ilahi-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/33178831/rehan-ilahi)

To discuss a project, get in touch through the [portfolio](https://rehan-illahi.vercel.app/) or [LinkedIn](https://www.linkedin.com/in/mrehanilahi).

</div>
