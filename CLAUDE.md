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
