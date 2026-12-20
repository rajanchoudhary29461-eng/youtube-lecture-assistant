# LectureForge — YouTube Lecture Assistant

A mobile-friendly study tool. Paste a YouTube URL to retrieve available caption tracks, preview/copy/download the transcript, and prepare ChatGPT prompts for detailed textbook-style notes, concise revision notes, or transcript-grounded quizzes.

## First version
- Validates YouTube watch, youtu.be, Shorts, embed and live URLs.
- Retrieves available caption tracks through a Cloudflare Worker endpoint.
- Prefers English captions when available; otherwise selects a track returned by YouTube.
- Displays, copies and downloads transcript text as UTF-8 .txt with timestamps.
- Prepares transcript-grounded prompts for ChatGPT.
- No OpenAI API key, AI API billing, accounts, database or transcript persistence.

## Deploy with Cloudflare Workers Builds
This repository is configured for **Workers Static Assets**. Connect the GitHub repository to a Cloudflare Worker using Workers Builds.

- Worker project name: `youtube-lecture-assistant`
- Git repository: `rajanchoudhary29461-eng/youtube-lecture-assistant`
- Production branch: `main`
- Build command: leave blank
- Deploy command: `npx wrangler deploy`
- Preview command: `npx wrangler preview`

The `wrangler.jsonc` file configures the Worker entry point, static asset directory and API routing. Keep the Cloudflare Worker project name identical to the `name` in `wrangler.jsonc`.

## How transcript retrieval works
The Worker requests the YouTube watch page, reads its caption-track metadata, then requests the selected timed-text track. It does not download video or use an API token. This uses an unofficial YouTube page/player interface and can stop working if YouTube changes its behavior or blocks automated requests.

## AI notes and quizzes
The website prepares a prompt and copies it to the clipboard, then opens ChatGPT. Paste the prompt into ChatGPT to generate the detailed notes, revision notes or quiz. This deliberate copy/paste handoff uses the ChatGPT model available in your account and does not require an OpenAI API key. The website itself does not embed or call ChatGPT directly.

## Limitations
- Videos with disabled, restricted or unavailable captions cannot be transcribed.
- YouTube may block automated requests or change its internal page format.
- Very long transcripts may exceed ChatGPT's message/context limits; split them into sections if needed.
- No accounts, saved history, cloud database or transcript persistence are included.

## Privacy
No database is used. The video ID is sent to this app's Cloudflare Worker, which requests the YouTube watch page and caption track. Transcript text remains in the browser tab until it is cleared or closed. Do not use this prototype with confidential material.
