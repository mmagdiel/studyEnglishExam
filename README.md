# Grammar Master

A web app to practice advanced English grammar by reading, analyzing, writing and speaking. I built it to prepare for a hard English exam, and I passed. Several classmates installed it on their phones to study too.

**[Open the app](https://english.canvastetic.cloud/)**

![Speaking exercise: a sentence, a button to listen to it and a microphone to repeat it](docs/speak.png)

## What it does

21 grammar topics, 104 communicative goals and 1,058 exercises. Each topic has five modes:

| Mode | What you practice |
| --- | --- |
| Study | What each structure is for, with examples |
| Read | Recognizing the intent of a sentence |
| Structures | Identifying the grammatical form, then its purpose |
| Speak | Listening to a sentence and repeating it (shadowing) |
| Write | Putting shuffled words in order |

**The test** mixes every topic: 12 random exercises, and it ends at the third mistake. It does not tell you which topic each exercise comes from.

## How it is built

- **[Astro](https://astro.build)** generates static pages; **React** runs the interactive exercises; **Tailwind CSS** styles them.
- **Web Speech API** reads sentences aloud and recognizes speech, with no paid services.
- **PWA**: a service worker generated at build time stores every page, so the installed app opens offline.
- **Docker + nginx** serve the static files.

### Decisions and trade-offs

- **No accounts, no backend.** Scores stay in the browser (localStorage). Simple and private, but progress does not move between devices.
- **Speaking depends on the browser.** Where speech recognition is missing or the microphone is blocked, the test uses other exercises instead.
- **The speaking score is simple.** It compares the recognized words with the sentence, and 80% is a pass. It does not grade accent or intonation.
- **Types protect the content.** Every exercise points to a goal of its topic; a wrong goal id is a compile error (`src/data/topics/defineTopic.ts`).

## Project structure

```text
src/
├── components/     Header, topic view, test and one component per mode
├── data/topics/    The content: one file per topic, plus its structure exercises
├── lib/            Speech, test, text comparison and install helpers
├── pages/          Home, topics and test
└── types/          Domain types for topics and exercises
integrations/pwa.mjs    Writes the service worker after each build
```

To add a topic, create a file in `src/data/topics/` with `defineTopic` and register it in `src/data/topics/index.ts`.

## Run it locally

Requires Node 22.23.4 or newer.

```sh
npm install
npm run dev       # http://localhost:4321
npm run build     # type check and static build into dist/
npm run preview   # serve the build
```

## Deploying to Coolify

The site is fully static. The `Dockerfile` builds it with Node (`npm run build`) and serves `dist/` with nginx (`nginx.conf`).

1. In Coolify: **New Resource → Public/Private Repository**, pick this repo and branch.
2. **Build Pack:** `Dockerfile` (Base Directory `/`, Dockerfile location `/Dockerfile`).
3. **Ports Exposes:** `80`.
4. Add a domain with `https://`. HTTPS is required: browsers only allow the microphone (Speak exercises) on secure pages.
5. Deploy. No environment variables are needed.

Test it locally with Docker:

```sh
docker build -t grammar-master .
docker run --rm -p 8080:80 grammar-master   # → http://localhost:8080
```

Test scores are saved in each visitor's browser (localStorage), so redeploying doesn't reset them.

## Installing as an app (PWA)

The home page shows an **Install** card when the browser can install the site:

- **Chrome / Edge / Android:** the button opens the browser's install dialog.
- **iPhone / iPad (Safari):** the button explains *Share → Add to Home Screen*.
- The card hides itself once the app is installed.

Pieces involved: `public/site.webmanifest`, the icons in `public/`, and `integrations/pwa.mjs`, which writes `dist/sw.js` after each build. That service worker precaches every page and asset, so the installed app also works offline. Each deploy gets a new cache name, and pages are fetched from the network first, so updates appear on the next visit. Installation requires HTTPS (or `localhost`). The service worker is only registered in production builds (`npm run build && npm run preview`), not in `npm run dev`.
