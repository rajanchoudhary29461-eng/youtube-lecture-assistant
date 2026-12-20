# LectureForge — YouTube Lecture Assistant

A mobile-friendly personal study tool. Paste a YouTube URL to retrieve available caption tracks, preview/copy/download the transcript, and prepare ChatGPT prompts for detailed textbook-style notes, concise revision notes, or transcript-grounded quizzes.

## Features in this first version
- Validates YouTube watch, youtu.be, Shorts, embed and live URLs.
- Retrieves caption tracks server-side through a Cloudflare Pages Function.
- Prefers English captions when available; otherwise selects a track returned by YouTube.
- Displays, copies and downloads transcript text as UTF-8 .txt with timestamps.
- Prepares transcript-grounded prompts for ChatGPT.
- No OpenAI API key, AI API billing, accounts, database or transcript persistence.

## Free deployment with Cloudflare Pages
1. Sign in to Cloudflare and open **Workers & Pages → Create application → Pages → Connect to Git**.
2. Connect this GitHub repository.
3. Set production branch to `main`.
4. Framework preset: **None**.
5. Build command: leave blank (or `exit 0` if the dashboard requires one).
6. Build output directory: `.` (repository root).
7. Deploy. Future pushes to `main` trigger deployments.

Cloudflare Pages serves static files at no charge on its Free plan. The transcript API runs as a Pages Function and counts against Workers Free quotas; check current limits in Cloudflare's documentation.

## How the transcript endpoint works
The Pages Function requests the YouTube watch page, reads the player caption-track metadata, then requests the selected timed-text track. It does not download video or use an API token. This is an unofficial method and can break if YouTube changes its page/player behavior or blocks automated requests.

## AI notes and quizzes
The browser prepares a prompt and copies it to the clipboard, then opens ChatGPT. Paste the prompt into ChatGPT to create the detailed notes, revision notes or quiz. This deliberate copy/paste handoff uses the ChatGPT model available in your account and does not require an OpenAI API key. This website does not embed or call the ChatGPT model directly.

## Limitations
- Videos with disabled, restricted or unavailable captions cannot be transcribed.
- YouTube may block automated requests or change its internal page format.
- Very long transcripts may exceed ChatGPT's message/context limits; split them into sections if needed.
- No accounts, saved history, cloud database or transcript persistence are included. Pages Functions requests count against the Workers Free daily quota; the static asset requests are free and unlimited when routing is limited to the API path.

## Privacy
No database is used. The video ID is sent to this app's Cloudflare Function, which requests the YouTube watch page and caption track. Transcript text remains in the browser tab until it is cleared or closed. Do not use this prototype with confidential material.
