<div align="center">

# Rehan Illahi

### Full-Stack Software Developer
**Mobile · Android TV · Web · SaaS · AI & Data · Business Systems**

I design and build software: our own products on Google Play and the App Store, and services for others. Flutter apps, Android TV experiences, full-stack web platforms, AI-enabled tools and internal business systems.

[![Portfolio](https://img.shields.io/badge/Portfolio-rehan--illahi.vercel.app-0A66C2?style=for-the-badge&logo=vercel&logoColor=white)](https://rehan-illahi.vercel.app/)
[![All Repositories](https://img.shields.io/badge/GitHub-All%20Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rehann199?tab=repositories)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mrehanilahi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mrehanilahi)
[![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-Rehan%20Ilahi-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/33178831/rehan-ilahi)

</div>

---

## About

I build software across the full product lifecycle: architecture and UI, development, integrations, testing and release. My public work covers:

- **Full-stack web applications** and SaaS-style products
- **Flutter mobile apps**, many of them live on Google Play
- **Android TV apps** with D-pad focus navigation and remote-first interaction
- **AI-powered applications**: retrieval-augmented assistants, NLP pipelines and ML-based estimation
- **Custom business software**: ledgers, dashboards and operations tools
- **Backends and APIs** on FastAPI, Express, Django, Cloudflare Workers and Firebase
- **App growth**: store-listing optimisation (ASO), localisation and launch campaigns, run regularly on our own apps
- **Product sales**: our own apps and games are available to buy or license (see [Products for Sale](#products-for-sale))

The work below is split into two groups: [Products](#products), our own apps, and [Services](#services), work we build for others.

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

## Products

Our own apps and games: the ones live in the stores, and the ones coming soon.

### Kalendra AI: scheduling assistant
A calendar assistant that lets people view, create and adjust events through conversation: unified Google and Outlook accounts, day, week, month and schedule views, and an in-app assistant that proposes actions the user confirms before anything is written.

- **Stack:** Flutter · Dart · Firebase Auth · OAuth calendar connect
- **Engineering:** streamed assistant turns with a hard confirmation boundary before destructive actions, centralised OAuth token refresh across multiple accounts, partial vs. full overlap conflict layout, and widget tests around conflicts and confirmations.
- [Source](https://github.com/rehann199/kalendra-ai) · [Google Play](https://play.google.com/store/apps/details?id=com.calendai.calendai) · [App Store](https://apps.apple.com/pk/app/kalendra-ai-calendar-assistant/id6754331667)

### Hearthboard: split-flap social board
A social app for very short messages: friends see posts in-app and on a split-flap-styled home-screen widget. On Google Play as **Hearth: Widget for Friends**.

- **Stack:** Flutter · Dart · Kotlin · Swift · Firebase · Play Billing · StoreKit · Cloudinary
- **Engineering:** native home-screen widgets rendered from off-screen Flutter layouts, Firestore-backed social graph (friends, blocks, reactions), tiered subscriptions, push notifications via serverless handler
- [Source](https://github.com/rehann199/hearthboard) · [Google Play](https://play.google.com/store/apps/details?id=com.hearthboard.hearthboard)

### Products for Sale

**Our products are for sale.** Every app and game listed under Products (35 in all) can be **acquired outright or licensed for your own business**. Services work is not part of the sale.

The apps with the most reach (Google Play downloads, as shown on each listing):

| App | What it is | Platform | Downloads | Links |
|---|---|---|---|---|
| **Animal Ringtone Sounds & Tones** | Animal and bird sound library and ringtone app with offline downloads, recordings and community feed. | Android | 50K+ | [Google Play](https://play.google.com/store/apps/details?id=com.animalringtones.sounds.ringtone) · [Source](https://github.com/rehann199/animal-ringtone) |
| **2D Turbo Racing** | Top-down 2D arcade racing game for Android, iOS and Android TV with garage, store and cloud-synced progress. | Android · iOS · Android TV | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.turborg2d.racing) · [App Store](https://apps.apple.com/pk/app/turbo-racing-arcade-car-game/id6764758733) · [Live link](https://fw-global-orpin.vercel.app/demos/2d-turbo-racing/race/index.html) · [Source](https://github.com/rehann199/2d-turbo-racing) |
| **Speaker Cleaner: Water Fix** | Android utility that plays synthesized tone sequences through the loudspeaker, plus a speaker test. | Android | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.speakercleaner) · [Source](https://github.com/rehann199/speaker-cleaner) |
| **Volume Booster Sound EQ** | Android and iOS audio-tuning app with boost dial, 10-band equalizer, 20 presets and a built-in music player. | Android · iOS | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=com.volume.soundbooster) · [App Store](https://apps.apple.com/pk/app/volume-booster-sound-equalizer/id6786739677) · [Source](https://github.com/rehann199/volume-booster) |
| **Resetta** | Illustrated burnout self-tracker: 12-question baseline, 3 daily questions, smoothed score and Recovery Mode. | Android · iOS | 5K+ | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.resetta) · [App Store](https://apps.apple.com/pk/app/resetta-daily-stress-mood/id6785867348) · [Source](https://github.com/rehann199/resetta) |
| **Tranquil: Sleep & Relax** | Ambient video-and-sound app on five platforms (Mobile, Android TV, Fire TV, Apple TV) from three codebases. | Android · iOS · Android TV · Fire TV · Apple TV | 5K+ | [Google Play](https://play.google.com/store/apps/details?id=com.tranquil.androidtv) · [App Store](https://apps.apple.com/pk/app/tranquil-sleep-relax/id6772150691) · [Source](https://github.com/rehann199/tranquil) |

**Interested?** [Contact us about buying](https://futurewatch.co/contact?type=product) or email [rehan@futurewatch.co](mailto:rehan@futurewatch.co) and say which product and whether you want to buy or license it.

### Product Catalogue

Store links, names and descriptions follow the store listings. Download counts are Google Play's, shown for apps with 5K+ downloads.

#### On the stores (30)

| App | What it is | Platform | Downloads | Links |
|---|---|---|---|---|
| **Animal Ringtone Sounds & Tones** | Animal and bird sound library and ringtone app with offline downloads, recordings and community feed. | Android | 50K+ | [Google Play](https://play.google.com/store/apps/details?id=com.animalringtones.sounds.ringtone) · [Source](https://github.com/rehann199/animal-ringtone) |
| **2D Turbo Racing** | Top-down 2D arcade racing game for Android, iOS and Android TV with garage, store and cloud-synced progress. | Android · iOS · Android TV | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.turborg2d.racing) · [App Store](https://apps.apple.com/pk/app/turbo-racing-arcade-car-game/id6764758733) · [Live link](https://fw-global-orpin.vercel.app/demos/2d-turbo-racing/race/index.html) · [Source](https://github.com/rehann199/2d-turbo-racing) |
| **Speaker Cleaner: Water Fix** | Android utility that plays synthesized tone sequences through the loudspeaker, plus a speaker test. | Android | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.speakercleaner) · [Source](https://github.com/rehann199/speaker-cleaner) |
| **Volume Booster Sound EQ** | Android and iOS audio-tuning app with boost dial, 10-band equalizer, 20 presets and a built-in music player. | Android · iOS | 10K+ | [Google Play](https://play.google.com/store/apps/details?id=com.volume.soundbooster) · [App Store](https://apps.apple.com/pk/app/volume-booster-sound-equalizer/id6786739677) · [Source](https://github.com/rehann199/volume-booster) |
| **Resetta** | Illustrated burnout self-tracker: 12-question baseline, 3 daily questions, smoothed score and Recovery Mode. | Android · iOS | 5K+ | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.resetta) · [App Store](https://apps.apple.com/pk/app/resetta-daily-stress-mood/id6785867348) · [Source](https://github.com/rehann199/resetta) |
| **Tranquil: Sleep & Relax** | Ambient video-and-sound app on five platforms (Mobile, Android TV, Fire TV, Apple TV) from three codebases. | Android · iOS · Android TV · Fire TV · Apple TV | 5K+ | [Google Play](https://play.google.com/store/apps/details?id=com.tranquil.androidtv) · [App Store](https://apps.apple.com/pk/app/tranquil-sleep-relax/id6772150691) · [Source](https://github.com/rehann199/tranquil) |
| **Applocker: Lock Gallery Photo** | Lock apps, photos and videos with a secure app locker and gallery privacy. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.applocker) · [Source](https://github.com/rehann199/securelock) |
| **Deep Rest: Sleep Sounds** | Android ambient-audio player: 24 looping sounds in six categories with sleep timer and offline cache. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.sleepsounds) · [Source](https://github.com/rehann199/sleep-sounds) |
| **Directions: Arrow Escape Games** | Solve arrow puzzles, escape tricky paths and master challenging direction games. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.arrow_escape) · [Live link](https://fw-global-orpin.vercel.app/demos/directions/index.html) · [Source](https://github.com/rehann199/directions) |
| **DocReader Pro** | Mobile document reader, scanner and PDF toolbox with on-device OCR, merge, split, compress and convert. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.docreader.pro) · [App Store](https://apps.apple.com/pk/app/docreader-pro-pdf-doc-view/id6786748623) · [Source](https://github.com/rehann199/doc-reader) |
| **Draw To Music: Drawing Sounds** | Draw, create and enjoy a fun drawing experience with music and creative sounds. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.drawmusic) · [Source](https://github.com/rehann199/draw-music) |
| **Fluenta: AI English Tutor** | English-learning Flutter app: bundled CEFR lessons and roleplay plus AI chat and pronunciation checks. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.fluenta) · [Source](https://github.com/rehann199/fluentta-ai) |
| **Footprint: Carbon Tracker** | Track your carbon footprint and impact from daily life. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.carbonfootprint) · [Source](https://github.com/rehann199/footprint-showcase) |
| **FW: Smart Transfer Data Switch** | Android phone-to-phone file transfer over local Wi-Fi with QR/code pairing and a Phone Clone mode. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.smarttransfer) · [Source](https://github.com/rehann199/smart-transfer) |
| **Hangman TV: Word Puzzle Game** | Word-guessing game with a touch Mobile app and a remote-driven Android TV app sharing one design. | Android · Android TV | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.hangman) · [Source](https://github.com/rehann199/hangman) |
| **Heads Up To Go: Charades TV** | Remote-controlled charades party game for Android TV with timed turns and D-pad scoring. | Android TV | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.headsuptogo) · [Source](https://github.com/rehann199/heads-up-to-go) |
| **Hearth: Widget for Friends** | Send tiny messages to friends' home screen widgets and TV. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=com.hearthboard.hearthboard) · [Source](https://github.com/rehann199/hearthboard) |
| **Kalendra AI Calendar Assistant** | A calendar assistant that unifies Google and Outlook calendars and proposes changes you confirm. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.calendai.calendai) · [App Store](https://apps.apple.com/pk/app/kalendra-ai-calendar-assistant/id6754331667) · [Source](https://github.com/rehann199/kalendra-ai) |
| **Ledger Wise** | Minimal expense tracker: quick entry, monthly goal, analytics, CSV/PDF export, optional cloud sync. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.ledgerwise.app) · [App Store](https://apps.apple.com/pk/app/ledger-wise/id6756644842) · [Source](https://github.com/rehann199/ledgerwise) |
| **Loan & EMI Calculator** | Android loan calculator and tracker with amortization, prepayment, comparison tools and 15 languages. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.emicalculator) · [Source](https://github.com/rehann199/loan-emi) |
| **Minesweeper: Puzzle Game** | Classic Minesweeper across four platforms: Flutter mobile, Android TV, and native SwiftUI Apple TV. | iOS | — | [App Store](https://apps.apple.com/pk/app/minesweeper-puzzle-game/id6766427737) · [Source](https://github.com/rehann199/minesweeper) |
| **Mosquito Smash Slingshot** | Smash mosquitoes with a slingshot and protect your peaceful sleep. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.buzzoff) · [Source](https://github.com/rehann199/mosquito-smash) |
| **Pulse: Burnout & Stress Check** | Local-first Flutter app for daily work-stress self-reflection with a smoothed score and drivers. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=app.pulse.daily) · [App Store](https://apps.apple.com/pk/app/pulse-burnout-stress-check/id6770918012) · [Source](https://github.com/rehann199/pulse-burnout) |
| **PulseBP: Blood Pressure Log** | Local-first Android log for blood pressure and wellness metrics with trends, reminders and PDF/CSV reports. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.futurewatch.pulsebp) · [Source](https://github.com/rehann199/pulsebp) |
| **Quiet Fan: Sleep Fan Sounds** | Android fan and appliance sound player: 31 looping sounds, sleep timer with fade-out, offline cache. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.fansounds) · [Source](https://github.com/rehann199/quietfan) |
| **Slim Track: Weight Loss & BMI** | Local-first weight and BMI tracker built around unit-consistent, unrounded calculations. | Android · iOS | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.slimtrack) · [App Store](https://apps.apple.com/pk/app/slim-track-weight-loss-bmi/id6781175781) · [Source](https://github.com/rehann199/slim-track) |
| **Smart Stud Finder & Detector** | Find metal objects with a smart stud finder, wall scanner and metal detector. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=co.fwglobal.stud_finder) · [Source](https://github.com/rehann199/smart-stud-finder-detector) |
| **World of Words: Search Puzzle** | Find hidden words, solve puzzles and enjoy relaxing word search games. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=com.futurewatch.wordverse) · [Source](https://github.com/rehann199/world-of-words) |
| **Would You Rather TV Party Game** | Pass-the-remote Android TV party game: players vote on two-option questions and the majority scores. | Android TV | — | [Google Play](https://play.google.com/store/apps/details?id=com.wouldyourather.would_you_rather_tv) · [Source](https://github.com/rehann199/would-you-rather) |
| **Yogalates: Yoga & Pilates** | Yoga, Pilates and home workouts with fitness plans. | Android | — | [Google Play](https://play.google.com/store/apps/details?id=com.yoglates.yogalates_female_workout) · [Source](https://github.com/rehann199/yogalates) |

#### Coming soon (5)

| App | What it is | Platform | Case study |
|---|---|---|---|
| **Whistle Panic!** | A fast pressure-cooker timing game. | Android · iOS | [Coming soon](https://github.com/rehann199/whistle-panic) |
| **Ludo Pow!** | Comic-style Ludo and Snakes & Ladders, online or offline. | Android · iOS | [Coming soon](https://github.com/rehann199/ludo-pow) |
| **Bruh Box** | A prank soundboard: record your own sounds and share them. | Android · iOS | [Coming soon](https://github.com/rehann199/bruh-box) |
| **Photo Editor: Retouch & Filter** | Retouch portraits, apply filters and fine-tune light and colour. | Android · iOS | [Coming soon](https://github.com/rehann199/photo-editor) |
| **Ghost Detector** | Simulated ghost hunting for entertainment only. | Android · iOS | [Coming soon](https://github.com/rehann199/ghost-detector) |

---

## Services

Work we build for others: client projects, websites and earlier builds.

### Al Noor: construction ledger ERP
A web ledger for a construction company that replaces an Excel workbook: a Main Ledger of payments and receipts with Head, Item, Merchant and Account drill-downs showing billed, paid and due.

- **Stack:** React · Vite · Tailwind · Cloudflare Workers · Hono · Drizzle · D1 (SQLite)
- **Engineering:** integer-minor-unit money handling, derived due amounts rolled up across sub-ledgers, JWT sign-in with a read-only role, audit log, and a verified Python Excel-import pipeline
- [Source](https://github.com/rehann199/al-noor) · [Live app](https://app-eight-brown-88.vercel.app/login)

### AI-LMS: learning platform with grounded AI tools
A learning management system where instructors and students get AI tools grounded in the course's own material: quizzes, assignments, summaries, flashcards, practice questions and lecture chat.

- **Stack:** Next.js · React · TypeScript · FastAPI · LangGraph · Supabase (Postgres + pgvector) · Llama models
- **Engineering:** generate-verify-regenerate LangGraph pipelines with instructor feedback, hybrid keyword + vector retrieval scoped to selected documents, LoRA fine-tuned verifier model
- [Source](https://github.com/rehann199/ai-lms) · [Live link](https://fw-global-orpin.vercel.app/demos/ai-lms/index.html)

### All services work (32)

| Project | What it does | Stack | Links |
|---|---|---|---|
| **Inside the Boathouse** | A rowing performance web app we created for athlete testing, squad standards and development reviews. | React · Firebase | [Visit the platform](https://insidetheboathouse.com) · [Case study](https://github.com/rehann199/inside-the-boathouse) |
| **Lumen Touch (Android app)** | We created this Android app that plays an animated effect when the phone is unlocked. | React · Capacitor · Java | [Google Play](https://play.google.com/store/apps/details?id=com.lumentouch.app) · [Case study](https://github.com/rehann199/lumen-touch) |
| **Lumen Touch website** | The product website we created for Lumen Touch, with effect preview, legal pages and contact form. | TanStack Start · Supabase | [Live site](https://lumentouch.app) · [Case study](https://github.com/rehann199/lumen-touch-website) |
| **VAULT app** | A web app we created where sponsors fund challenges that people enter with a photo or video. | React · TanStack · Supabase | [Open the app](https://app.vaultchallenges.com) · [Case study](https://github.com/rehann199/vault-challenges) |
| **VAULT website** | The marketing website we created for VAULT, with separate pages for sponsors and creators. | Web | [Visit the website](https://vaultchallenges.com) · [Case study](https://github.com/rehann199/vault-website) |
| **Vango** | Van transport booking and live tracking app. | Flutter · Firebase | [Live web app](https://vango-7a661.web.app/app/) · [Case study](https://github.com/rehann199/vango) |
| **Vango website** | Landing site that introduces Vango and opens the web app. | React · Vite | [Live site](https://vango-7a661.web.app) · [Case study](https://github.com/rehann199/vango-website) |
| **MediReport** | A platform we created for digital lab report delivery: a private link, a matching PDF and WhatsApp delivery. | React · Hono · Cloudflare · Supabase | [Case study](https://github.com/rehann199/medireport) |
| **AcctVinza** | An escrow marketplace we created for buying and selling digital accounts. | Next.js · Express · PostgreSQL | [Visit the site](https://acctvinza.com) · [Case study](https://github.com/rehann199/acctvinza) |
| **Kalendra Website** | The public site and waitlist for Kalendra, built with hand-made motion. | React · Vite · GSAP | [Live site](https://getkalendra.com/) · [Case study](https://github.com/rehann199/kalendra-website) |
| **Al Noor** | Construction ledger ERP replacing an Excel workbook. | React · Cloudflare Workers · D1 | [Live app](https://app-eight-brown-88.vercel.app/login) · [Case study](https://github.com/rehann199/al-noor) |
| **HIK Textiles** | Company website for a yarn manufacturer. | React · Tailwind CSS · EmailJS | [Live site](https://hiktextiles.com/) · [Case study](https://github.com/rehann199/hik-textiles) |
| **Future Watch website** | Company website of a small app studio: catalogue, policies and admin area. | React · TypeScript · Netlify | [Live site](https://futurewatch.co) · [Case study](https://github.com/rehann199/future-watch) |
| **FW Global website** | Company website and operations console driven by a live product registry. | React · TypeScript · shadcn/ui | [Live site](https://fwglobal.co) · [Case study](https://github.com/rehann199/fw-global) |
| **AI-LMS** | Learning platform with AI tools grounded in course material. | Next.js · FastAPI · LangGraph | [Live link](https://fw-global-orpin.vercel.app/demos/ai-lms/index.html) · [Case study](https://github.com/rehann199/ai-lms) |
| **Price-Matic** | Appliance marketplace with seller chat and ML price estimate. | React Native · Supabase · FastAPI | [Live link](https://fw-global-orpin.vercel.app/demos/price-matic/index.html) · [Case study](https://github.com/rehann199/price-matic) |
| **Research-Assistant-X** | Research-paper recommender with a retrieval-augmented assistant. | Python · Streamlit · Milvus · Gemini | [Live link](https://fw-global-orpin.vercel.app/demos/research-assistant-x/index.html) · [Case study](https://github.com/rehann199/research-assistant-x) |
| **Event-Nest** | Event ticket booking with Stripe Checkout and QR e-tickets. | React · Express · MongoDB | [Live link](https://fw-global-orpin.vercel.app/demos/event-nest/index.html) · [Case study](https://github.com/rehann199/event-nest) |
| **AGRO-SCAN** | Crop-health scanning from a canopy photo. | FastAPI · NumPy · Chart.js | [Live link](https://fw-global-orpin.vercel.app/demos/agro-scan/index.html) · [Case study](https://github.com/rehann199/agro-scan) |
| **Docu-Scan** | Legal document classification and search. | FastAPI · spaCy · Elasticsearch | [Live link](https://fw-global-orpin.vercel.app/demos/docu-scan/index.html) · [Case study](https://github.com/rehann199/docu-scan) |
| **Code-Spark** | Gamified coding-practice platform. | Django · Celery · Redis · Judge0 | [Live link](https://fw-global-orpin.vercel.app/demos/code-spark/index.html) · [Case study](https://github.com/rehann199/code-spark) |
| **FinFlow** | Transaction monitoring and fraud-detection dashboard. | Streamlit · Kafka · PySpark | [Live link](https://fw-global-orpin.vercel.app/demos/fin-flow/index.html) · [Case study](https://github.com/rehann199/fin-flow) |
| **Fleet-Track** | Courier and fleet dashboard concept. | Leaflet · Express · Socket.IO | [Live link](https://fw-global-orpin.vercel.app/demos/fleet-track/index.html) · [Case study](https://github.com/rehann199/fleet-track) |
| **Edul-Insights** | Academic analytics dashboard for at-risk students. | Dash · Plotly · scikit-learn | [Live link](https://fw-global-orpin.vercel.app/demos/edul-insights/index.html) · [Case study](https://github.com/rehann199/edul-insights) |
| **Vizboard** | Interactive dashboard with 15 chart types on synthetic data. | Streamlit · Plotly · Folium | [Live link](https://fw-global-orpin.vercel.app/demos/vizboard/index.html) · [Case study](https://github.com/rehann199/modern-dashboard) |
| **AI Metrics Visualizer** | Dashboard of AI model metrics with animated counters. | Streamlit · Plotly | [Live link](https://fw-global-orpin.vercel.app/demos/ai-metrics-visualizer/index.html) · [Case study](https://github.com/rehann199/ai-metrics-visualizer) |
| **AI Voice Assistant** | Clinic dashboard with typed or voice commands. | FastAPI · SQLite · NLTK | [Live link](https://fw-global-orpin.vercel.app/demos/ai-voice-assistant/index.html) · [Case study](https://github.com/rehann199/ai-voice-assistant) |
| **ChatbotX** | Education-support chat prototype. | React · Material UI · Socket.IO | [Live link](https://fw-global-orpin.vercel.app/demos/chatbotx/index.html) · [Case study](https://github.com/rehann199/chatbotx) |
| **2D Mario** | Desktop platformer that started from a public tutorial and was extended. | Python · pygame | [Live link](https://fw-global-orpin.vercel.app/demos/2d-mario/index.html) · [Case study](https://github.com/rehann199/2d-mario) |
| **Mood Screen** | Ambient video app for phone and Android TV. | Flutter · Riverpod · Kotlin | [Case study](https://github.com/rehann199/mood-screen) |
| **Truth or Lie TV** | Party game for Android TV played with the remote. | Kotlin · Android TV | [Case study](https://github.com/rehann199/truth-or-lie) |
| **World Clock TV** | World clock for Android TV with a searchable city database. | Flutter · Kotlin · SQLite | [Case study](https://github.com/rehann199/world-clock) |

[**View all repositories →**](https://github.com/rehann199?tab=repositories) · [**Full portfolio →**](https://rehan-illahi.vercel.app/)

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
- **Buying one of our products**: every app and game under [Products](#products) is for sale or licence

<div align="center">

[![View Portfolio](https://img.shields.io/badge/View%20Portfolio-0A66C2?style=for-the-badge&logo=vercel&logoColor=white)](https://rehan-illahi.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-rehann199-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rehann199)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mrehanilahi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mrehanilahi)
[![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-Rehan%20Ilahi-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/33178831/rehan-ilahi)

To discuss a project, get in touch through the [portfolio](https://rehan-illahi.vercel.app/) or [LinkedIn](https://www.linkedin.com/in/mrehanilahi).

</div>
