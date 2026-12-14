# Clip Agent: stappenplan van v1 tot eindproduct

## Wat dit is

Dit is een bouwplan voor Claude Code. Het eindproduct is een halfautomatische clip-agent voor clipping campaigns (Content Rewards, Vyro en vergelijkbaar). De agent haalt nieuwe video's op van makers met een lopende campagne, kiest de sterkste momenten en maakt er verticale clips met ondertitels van. Die clips checkt hij tegen de regels van de campagne en hij zet ze klaar in een dashboard. Jij keurt goed en post zelf. Daarna houdt de agent bij hoeveel views en geld elke clip oplevert en leert hij wat werkt.

Posten blijft altijd handwerk. Dat is een bewuste keuze: automatisch massaal uploaden is precies wat platforms en campagnes afstraffen.

## Hoe je dit gebruikt

1. Maak een lege map, bijvoorbeeld `C:\Projects\clip-agent`, en open daar Claude Code.
2. Plak de prompt van Fase 0. Daarin zit ook de inhoud van `CLAUDE.md`, het bestand met de vaste regels dat Claude Code elke sessie leest.
3. Doe daarna één fase per sessie: plak de prompt, laat hem bouwen, test met de check bij "Klaar als" en laat hem committen.
4. Sla geen fases over en laat Claude Code nooit twee fases tegelijk doen. Elke fase bouwt op de vorige.
5. Nieuwe sessie of vastgelopen? Plak de herstartprompt onderaan dit bestand.

De prompts zijn in het Engels, net als bij je deal-hunter. Claude Code legt je na elke stap in het Nederlands uit wat hij gedaan heeft, dat staat in de regels.

## Het eindproduct in het kort

| Onderdeel | Draait op | Wat het doet |
|---|---|---|
| Server (dashboard, database, planner) | M720q in Docker | Houdt campagnes en jobs bij, ziet nieuwe video's, toont clips ter review, stuurt Discord-meldingen |
| GPU-worker | Game-pc (Windows, RTX 4060 Ti) | Pakt jobs op, transcribeert, kiest momenten, rendert clips en stuurt ze terug naar de server |
| CPU-fallback (optioneel) | M720q | Doet dezelfde jobs langzaam als de game-pc lang uit staat |
| Export | Nextcloud | Goedgekeurde clips met caption staan op je telefoon, klaar om te posten |

De route van één video: nieuwe video (RSS of campagnemap) → job → worker: transcript → kandidaatmomenten → scoren → knippen naar 9:16 → ondertitels → regelcheck → dashboard: jij reviewt → goedgekeurd naar Nextcloud → jij post → links invullen → views volgen → de agent leert wat werkte.

## Wat je vooraf nodig hebt

1. Claude Code op je game-pc.
2. Git en een GitHub-account (de private repo `clip-agent` maak je in Fase 0).
3. Een actuele NVIDIA-driver. Check in PowerShell met `nvidia-smi`.
4. Ollama voor Windows: een gratis lokaal taalmodel dat de momenten kiest.
5. Optioneel een Anthropic API-key, als je Claude via de API wilt laten kiezen. Let op: je Pro-abonnement telt niet voor de API, die betaal je per gebruik.
6. Een testvideo waar je rechten op hebt: bronmateriaal van een campagne waar je aan meedoet, of een eigen opname.

Python, uv en ffmpeg installeert Claude Code in Fase 0, pas nadat jij akkoord geeft.

## Spelregels (staan ook in CLAUDE.md)

1. Alleen clippen voor campagnes waar je aan meedoet. Bronmateriaal van een campagne mag je alleen voor die campagne gebruiken.
2. De agent post nooit zelf. Exporteren mag, posten doe jij.
3. Nooit views, likes of volgers kopen of nepverkeer gebruiken. Campagnes keuren clips met verdachte views af.
4. Downloaden van YouTube met yt-dlp valt formeel buiten de voorwaarden van YouTube, ook als de maker clippen toestaat. Gebruik bij voorkeur het bronmateriaal dat de campagne zelf aanlevert (vaak een Drive-map). YouTube-download staat per campagne standaard uit.

---

## Fase 0: project opzetten

**Doel:** van een lege map naar een werkend Python-project, met alle benodigde tools gecontroleerd.

**Klaar als:** `uv run clip-agent doctor` een tabel toont met groen voor Python, uv, ffmpeg (met NVENC en libass), GPU met VRAM, Ollama en Git, en de repo op GitHub staat.

````text
We are starting a new project called clip-agent in this empty folder. Do the following, in order:

1. Create CLAUDE.md with exactly the content between the === markers at the bottom of this message, and an empty PROGRESS.md.
2. Check what is installed on this Windows machine: Python 3.12, uv, Git, ffmpeg (and whether it supports h264_nvenc and libass), the NVIDIA driver and VRAM via nvidia-smi, and Ollama. For anything missing, tell me in Dutch what you want to install and how (prefer winget), and wait for my OK.
3. Set up the uv project with a src layout, a Typer CLI entry point called clip-agent, pytest, ruff, a .gitignore (data/, .env, video files), .env.example and config.yaml with sensible defaults.
4. Build `clip-agent doctor`: it checks all dependencies and prints a clear green/red table in Dutch, including the detected VRAM and which Whisper and LLM sizes will be used because of it.
5. Pull a default Ollama model that fits the detected VRAM (a 7 to 8B instruct model at Q4 for 8 GB; bigger is fine for 16 GB). Check which current models follow JSON instructions well, then tell me which one you picked and why.
6. git init, make the first commit, help me create the private GitHub repo clip-agent and push.

Then explain in Dutch what you did and how I run the doctor command.

=== CLAUDE.md ===
# clip-agent

## What this project is
A semi-automatic clipping agent for paid clipping campaigns (Content Rewards, Vyro and similar). It takes long-form source videos from creators who run a campaign, finds the strongest moments, renders vertical 9:16 clips with burned-in captions, checks them against the campaign rules and puts them in a review queue. The user approves clips and posts them himself. The agent then tracks views and estimated earnings and learns which clips perform.

## About the user
1. Ruben, Dutch, complete Python beginner: he cannot read code yet.
2. Main machine: Windows game PC (Ryzen 5 5500, 32 GB RAM, RTX 4060 Ti). Use PowerShell syntax for every command you give him.
3. Home server (phase 7 and later): Lenovo ThinkCentre M720q (i7 6c/12t, 32 GB RAM, no GPU), Debian 13, Docker, compose files in ~/docker/<name>/docker-compose.yml, reachable over Netbird at 100.97.0.95.
4. After every task, explain in short, plain Dutch what you built, why, and how he can test it. Avoid jargon; when a technical term is needed, explain it in one sentence.
5. Ask before installing system-wide software, changing PATH, or touching anything outside the project folder.
6. When giving server instructions, bundle all commands and check steps in one block and label where each runs (SSH on the M720q or PowerShell on Windows).

## Hard rules
1. Never upload or post clips to any platform automatically. Exporting files is fine; posting is always manual.
2. Never add anything that buys, fakes or inflates views, likes or followers.
3. Only process sources that belong to a configured campaign. Source footage is used for that campaign only.
4. Downloading from YouTube (yt-dlp) is only allowed when the campaign config has allow_youtube_download: true. The default is false.
5. Never commit secrets. Secrets live in .env (gitignored); keep .env.example up to date.
6. Never delete source videos, clips or user data without asking, except the automatic cleanup rules the user configured.
7. Do one phase at a time. If the user asks for something outside the current phase, say so and ask.

## Tech stack
1. Python 3.12, managed with uv. Package under src/clip_agent/, CLI via Typer: uv run clip-agent ...
2. ffmpeg for all cutting, cropping, encoding and subtitle burning. Use h264_nvenc when available, otherwise libx264.
3. faster-whisper for transcription with word-level timestamps (GPU: large-v3-turbo float16; CPU fallback: small int8).
4. LLM behind a provider interface: ollama (default, local) and anthropic (optional, key in .env). All LLM output is JSON, validated with Pydantic, with retries on invalid output.
5. Config in config.yaml plus one YAML file per campaign in campaigns/.
6. Storage: SQLite via SQLModel (from phase 6). Media in data/ (gitignored).
7. Dashboard (phase 6 and later): FastAPI + Jinja2 + HTMX + Tailwind via CDN, same style as his deal-hunter project.
8. Tests: pytest. Every module gets tests. Generate short test videos with ffmpeg so tests never need real footage. Mock the LLM and Whisper in unit tests; mark GPU tests as slow.

## GPU memory
The RTX 4060 Ti can have 8 GB or 16 GB VRAM: detect it at startup and pick model sizes to match. Never keep Whisper and the LLM loaded at the same time: transcribe, unload, then run the LLM.

## Project structure
```
clip-agent/
  CLAUDE.md, PROGRESS.md, README.md, config.yaml, .env.example
  campaigns/            one YAML per campaign
  eval/                 gold.yaml and saved eval results
  src/clip_agent/
    cli.py, config.py
    ingest/             local files, Drive folders, YouTube (opt-in), RSS watcher
    transcribe/         faster-whisper wrapper
    select/             candidate windows, LLM scoring, audio features, ranking
    render/             cutting, 9:16 layouts, face tracking, captions, hook text
    campaigns/          campaign profiles and rule checker
    export/             export packages, Nextcloud upload
    tracking/           posted clips, view stats, earnings, learning
    server/             FastAPI dashboard and job API
    worker/             job runner
  tests/
  data/                 sources, transcripts, output, export (gitignored)
```

## Workflow for every phase
1. Read this file and PROGRESS.md first.
2. Make a short plan, show it in Dutch, then build.
3. Run the tests and the phase's acceptance check yourself.
4. Update PROGRESS.md: what is done, what is next, known issues.
5. Update README.md (in Dutch, for the user) when commands change.
6. Commit with a clear message and push.
=== end of CLAUDE.md ===
````

---

## Fase 1: v1, van video naar ruwe clips

**Doel:** één commando dat van een lokaal videobestand drie losse clips maakt. Nog horizontaal en zonder ondertitels, maar de hele keten werkt.

**Klaar als:** `uv run clip-agent process "C:\pad\naar\video.mp4" --clips 3` in `data\output\<video>\` drie mp4's maakt, plus `transcript.json` en `clips.json` met per clip begin, eind, titel en reden. Je kijkt ze en minstens één is echt bruikbaar.

```text
Phase 1: build v1, the smallest end-to-end pipeline.

1. Command: clip-agent process <file> --clips N --lang auto
2. Transcribe with faster-whisper on the GPU with word timestamps. Cache transcript.json so a re-run skips transcription. Show a progress bar.
3. Build candidate windows of 15 to 60 seconds that start and end on sentence boundaries. Never cut mid-word.
4. Send the transcript in chunks to the LLM (provider interface: ollama now, anthropic as a working second provider) and score each candidate on: hook in the first 3 seconds, makes sense without context, has a payoff or punchline, emotion or surprise. Strict JSON output validated with Pydantic, retry on invalid JSON.
5. Pick the top N non-overlapping moments, add 0.3 s padding, cut them with ffmpeg (frame-accurate, re-encode) and normalise loudness to about -14 LUFS.
6. Write clips.json (start, end, duration, score, title suggestion, reason in Dutch) to data/output/<video>/ and print a Dutch summary table.
7. Tests with a generated test video; mock the LLM in unit tests.

Measure and report how long each step takes on my machine for a 20 minute video.
```

---

## Fase 2: verticaal 9:16

**Doel:** clips worden 1080x1920, met vier layouts:

1. `center`: vaste uitsnede uit het midden.
2. `track`: de uitsnede volgt het gezicht van de spreker.
3. `split`: facecam boven, gameplay onder (voor streamers).
4. `blur`: het hele beeld in het midden met een vervaagde versie als achtergrond.

Plus `auto`, die per clip de beste layout kiest.

**Klaar als:** dezelfde testvideo per layout een verticale clip oplevert, en bij `track` het gezicht in beeld blijft zonder schokkerige camerabewegingen.

```text
Phase 2: vertical 9:16 output (1080x1920) with layouts.

1. Add --layout center|track|split|blur|auto to clip-agent process.
2. track: detect faces with whatever installs cleanly on Windows with Python 3.12 (MediaPipe or OpenCV YuNet). Sample every few frames, smooth the crop path (dead zone plus easing) so the camera never jitters, and reset at scene cuts (PySceneDetect). With several faces, follow the one that is speaking if a simple audio/face heuristic does that reliably; otherwise follow the largest face.
3. split: facecam region on top, gameplay below. The facecam rectangle is stored per creator in config.yaml (x, y, w, h). Add clip-agent pick-region <file>: a tiny local web page that shows a frame where I drag a rectangle, which is then saved to config.
4. blur: full frame scaled to the width, with a blurred, zoomed copy as background.
5. auto: choose per clip (configured facecam → split, one stable face → track, otherwise blur) and log why.
6. Render with h264_nvenc when available. Keep audio in sync.
7. Tests for the crop-path smoothing with synthetic data.
```

---

## Fase 3: ondertitels en hook

**Doel:** woord-voor-woord ondertitels in shorts-stijl en een korte hook-tekst in de eerste seconden.

**Klaar als:** clips grote, leesbare ondertitels hebben (1 tot 3 woorden tegelijk, actief woord gemarkeerd) die precies op de spraak lopen en niet onder de knoppen van TikTok of Shorts vallen, plus een hook-titel bovenin tijdens de eerste seconden.

```text
Phase 3: captions and hook text.

1. Generate ASS subtitles (pysubs2) from the word timestamps: 1 to 3 words per caption, active word highlighted, bold outlined font, placed inside the safe zone (out of the bottom ~20% and the right edge where platform buttons sit).
2. Caption styles as presets in config.yaml (font, size, colours, highlight colour, max words, uppercase yes/no). Bundle one free font with the project (check its licence) so output looks the same everywhere.
3. Optional LLM pass that fixes spelling mistakes in the transcript but never changes timing. Creator names and recurring terms come from a per-creator glossary in config.yaml.
4. Hook text: the LLM writes a short hook (max 7 words) per clip, shown at the top for the first 2.5 seconds. Can be switched off per campaign.
5. Burn everything in with ffmpeg in a single render pass. Watch out for Windows path escaping in the subtitles filter.
6. Flags: --no-captions, --no-hook, --style <preset>.
```

---

## Fase 4: slimmere momentkeuze

**Doel:** betere clips door meer signalen te gebruiken dan alleen tekst, en meetbaar maken hoe goed de keuze is.

Dat meten werkt zo: jij zet in `eval\gold.yaml` voor 3 tot 5 video's welke momenten jij zelf zou clippen (bijvoorbeeld `12:30-13:05`). De agent kijkt hoeveel daarvan hij zelf ook vindt. Zo zie je of een aanpassing echt beter is of alleen anders.

**Klaar als:** `uv run clip-agent eval` een score geeft op jouw testset, en die score hoger is dan die van v1.

```text
Phase 4: better moment selection and a way to measure it.

1. Audio features per candidate: loudness peaks and sudden volume jumps (ffmpeg ebur128 or pyloudnorm), speech rate, share of silence. Add laughter/shout detection only if it is cheap and reliable.
2. Combine the LLM score and audio features into one ranking score, with weights in config.yaml. Remove near-duplicates and overlaps, keeping the best.
3. Two-pass LLM: a fast pass over all candidates, then a second pass that re-ranks the top 15 with more context and may trim the start to the strongest first sentence and the end right after the payoff.
4. Length targets per campaign, default 20 to 45 seconds.
5. Evaluation: eval/gold.yaml lists per video the moments I would clip (start-end). clip-agent eval runs the selector on those videos and reports hit rate (overlap of at least 50%) and the average rank of my moments. Save every eval result with a timestamp and git commit so versions can be compared.
6. Explain to me in Dutch how to fill gold.yaml and show one example entry.
```

---

## Fase 5: campagnes

**Doel:** de agent kent je campagnes en hun regels, checkt elke clip daartegen en maakt per clip een pakket dat klaar is om te posten.

Een campagneprofiel bevat: naam, platform (Content Rewards, Vyro, ...), CPM, maximale uitbetaling per clip, fee, deadline, toegestane platforms, bronnen, regels (duur, verplichte tags en hashtags, verboden woorden, layout, taal) en notities. Je plakt de briefing van de campagne erin, de agent zet die om in regels en jij leest ze na voordat ze opgeslagen worden.

**Klaar als:** `uv run clip-agent campaign add` van een geplakte briefing een profiel maakt dat je kunt nalezen, en `uv run clip-agent process --campaign <naam>` per clip een map oplevert met video, caption-tekst per platform, thumbnail en een regelcheck (groen of rood per regel).

```text
Phase 5: campaigns, rule checks and export packages.

1. Campaign profile in campaigns/<slug>.yaml: name, marketplace, cpm_usd, max_payout_per_clip, platform_fee, deadline, allowed_platforms, sources (local folder, Google Drive folder link, YouTube channel with allow_youtube_download, default false), rules, caption and hashtag requirements, banned words, length limits, preferred layout and caption style, notes.
2. clip-agent campaign add: I paste the campaign brief; the LLM turns it into a draft YAML with machine-checkable rules plus a separate list of rules it could not make checkable. Show the draft in Dutch and let me confirm or edit before saving. Never invent rules that are not in the brief.
3. Source ingest per campaign: local folder, public Google Drive folder download (an approach that does not need my Google password), YouTube only when allowed by the flag.
4. Rule checker on every rendered clip: duration, required text, hashtags and mentions in the caption, banned words in transcript and captions, required credit/watermark overlay if the brief asks for it, aspect ratio, file size. Output pass/fail per rule; rules that cannot be checked automatically show as "zelf checken".
5. Export package per clip in data/export/<campaign>/<clip>/: video.mp4, caption.txt with a version per platform (TikTok, Shorts, Reels) including required tags, thumbnail.jpg, check.json.
6. clip-agent process --campaign <slug> uses all of the campaign's settings.
```

---

## Fase 6: dashboard

**Doel:** een webpagina om clips te reviewen, in plaats van door mappen te klikken.

**Klaar als:** je op `http://localhost:8000` per campagne een wachtrij met nieuwe clips ziet. Je kunt ze afspelen, goedkeuren, afkeuren met een reden, begin en eind een paar seconden verschuiven en opnieuw laten renderen, en de caption aanpassen. Goedgekeurde clips gaan naar de exportmap. Het werkt ook op je telefoon.

```text
Phase 6: review dashboard.

1. FastAPI + Jinja2 + HTMX + Tailwind (CDN), SQLite via SQLModel. Move clip metadata from JSON files into the database, with an import for existing output.
2. Pages: campaigns overview (status, deadline, approved/rejected counts); review queue per campaign (video player, score, reason, rule-check badges, transcript snippet); clip detail with approve, reject with reason (preset reasons plus free text), nudge start/end by 0.5, 1 or 3 seconds and re-render, change layout or caption style and re-render, edit caption text.
3. A "nieuwe video verwerken" form: pick a campaign, upload or choose a file from the campaign source folder, number of clips. Runs in the background with a progress indicator.
4. Store every approve, reject and nudge as feedback; phase 8 uses it.
5. Mobile-friendly, I will also review on my phone.
6. Start with clip-agent serve. Bind to 127.0.0.1 by default.
```

---

## Fase 7: automatisch draaien (M720q + game-pc)

**Doel:** de agent werkt op de achtergrond. De M720q staat altijd aan, ziet nieuwe video's, maakt jobs en host het dashboard. Je game-pc pakt jobs op zodra hij aan staat en doet het zware GPU-werk. Je krijgt een Discord-melding als er clips klaarstaan, en goedgekeurde clips staan meteen in Nextcloud op je telefoon.

**Klaar als:** een maker iets nieuws uploadt of je een video in een campagnemap zet, en er zonder dat je iets doet (met de game-pc aan) een Discord-melding komt met een link naar de reviewqueue.

```text
Phase 7: split architecture and automation.

1. Server, in Docker on my M720q (Debian 13, compose file in ~/docker/clip-agent/docker-compose.yml): dashboard, SQLite, scheduler and a small job API. Workers authenticate with a token from .env.
2. Worker, native on my Windows game PC for GPU access: clip-agent worker polls the job API, fetches the source, runs the pipeline, uploads results (clips, thumbnails, metadata) to the server and reports progress and errors. If the PC shuts down mid-job, the job returns to the queue after a timeout. Set up Windows Task Scheduler so the worker starts minimised at login. The PC reaches the server over Netbird; check that Netbird runs there.
3. Optional CPU worker on the server (small Whisper model, int8) that only picks up jobs older than X hours. Disabled by default.
4. Source watcher on the server: YouTube channel RSS feeds (no API key needed) and campaign source folders. New videos become jobs for the matching campaign. Never download from YouTube without the campaign flag.
5. Discord webhook: a message when clips are ready (campaign, count, best score, link), when a job fails, and a daily summary.
6. Nextcloud export via WebDAV: approved clip packages go to a folder per campaign so they show up on my phone.
7. Security: the dashboard and job API are only reachable on my Netbird IP (100.97.0.95), never on 0.0.0.0. .env with chmod 600. Give me all server commands in one block, labelled where each runs.
8. Storage: automatically clean up sources and rejected clips after N days (configurable). Never touch approved clips.
```

---

## Fase 8: views volgen en leren

**Doel:** zien welke clips geld opleveren en de agent daarvan laten leren.

**Klaar als:** je in het dashboard bij een geposte clip de links invult en per clip en per campagne views, geschatte verdiensten en het oordeel van de campagne ziet. Zodra er genoeg data is, weegt de agent bij nieuwe clips mee wat bij jou eerder werkte.

```text
Phase 8: tracking, earnings and learning.

1. Per approved clip I can add the posted URLs (TikTok, Shorts, Reels) and the campaign verdict (pending, approved, rejected plus reason).
2. YouTube Shorts views via the official YouTube Data API v3 (API key in .env), refreshed a few times a day within quota. TikTok and Instagram: manual view entry in the dashboard for now, designed so an official API can be added later. No scraping of these platforms.
3. Earnings estimate per clip and per campaign: views / 1000 x CPM, minus the platform fee, capped at the max payout per clip. Label it clearly as an estimate; the campaign's own payout is leading.
4. Stats page: views per clip over time, and which layouts, caption styles, clip lengths, hook types and creators perform best, per campaign.
5. Learning: store features of every clip (scores, audio features, length, layout, hook, creator, posting time) with outcomes (my approve/reject, campaign verdict, views after 72 hours). From 100 labelled clips on, train a LightGBM model that predicts "good clip", report its accuracy on held-out data, and use it as an extra ranking signal with a weight in config.yaml. Commands: clip-agent train, plus a weekly retrain. Until then keep the heuristic.
6. Explain in Dutch, in a way I understand, what the model learned (its most important features).
```

---

## Fase 9: afronden en onderhoud

**Doel:** stabiel en makkelijk te onderhouden.

**Klaar als:** er een Nederlandse README is, back-ups draaien, updaten één commando is en alle tests groen zijn. Dan tag je v1.0.0.

```text
Phase 9: production polish.

1. Nightly backup of the SQLite database and configs on the server (keep 14 days), plus a restore command that we test once together.
2. clip-agent update on Windows (git pull, uv sync, restart the worker) and one documented command block for updating the server (git pull, docker compose up -d --build).
3. Health page in the dashboard: worker online/offline, queue length, disk space, last errors (like the System tab in my deal-hunter dashboard).
4. Structured logs with rotation, and clear Dutch error messages for common problems (CUDA not found, ffmpeg missing, Ollama not running, disk full, Netbird down).
5. Full Dutch README: daily use, adding a campaign, what to do when something breaks.
6. Run the full test suite, fix everything, tag v1.0.0 and push.
```

---

## Optioneel, na v1.0

1. Twitch- en Kick-VOD's met chatactiviteit als extra signaal: pieken in de chat wijzen vaak op een goed moment. Alleen voor campagnes die streams aanleveren.
2. Meerdere varianten per moment (andere hook, andere layout) om te testen wat beter scoort.
3. Een upload-helper voor je eigen YouTube-kanaal via de officiële API, die pas uploadt nadat jij per clip op een knop drukt. Zit bewust niet in het eindproduct, omdat handmatig posten veiliger is voor je accounts.

---

## Herstartprompt (nieuwe sessie of vastgelopen)

```text
Read CLAUDE.md and PROGRESS.md. Tell me in Dutch, in a few sentences, which phase we are in, what works, what is broken and what the next step is. Do not change anything until I say go.
```

## Als het vastloopt

1. **CUDA-fout op Windows** (dll niet gevonden bij faster-whisper): dit is een bekend Windows-probleem. Zeg tegen Claude Code: "faster-whisper can't find the CUDA/cuDNN DLLs, fix it and document the fix in the README".
2. **De clips zijn saai:** vul eerst `gold.yaml` beter en draai `clip-agent eval`. Pas pas daarna gewichten of prompts aan, anders weet je niet of het beter werd.
3. **Het Ollama-model geeft rommelige JSON:** laat Claude Code een ander model testen met `eval`, of gebruik tijdelijk de anthropic-provider.
4. **Claude Code doet te veel tegelijk:** stop hem, plak de herstartprompt en laat hem alleen de huidige fase afmaken.
