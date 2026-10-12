# 👁️ Conscious AI — Webapp

A web-based AI research assistant. Paste a URL or block of text and get an instant AI-generated summary, explanation, or answer — no installation required.

**Live app:** https://conscious-ai-webapp.vercel.app

## What It Is
A single-page web app that acts as a lightweight front end for an LLM. Unlike a browser extension, it requires no installation or permissions — it runs entirely in the browser tab, like any other website.

## Where & Why It's Used
- **Research and reading** — quickly get the gist of an article, paper, or documentation page before committing time to reading it in full.
- **Text analysis** — paste any block of text (notes, emails, excerpts) to summarize or explain it in plain language.
- **General Q&A** — ask a direct question and get a fast AI response.

It's built for anyone who wants AI assistance without installing a browser extension or app — just open the link.

## Features
- **Summarize URL** — condenses a webpage's likely content into a 5-point outline
- **Explain URL** — describes what a page is about and what a visitor would find there
- **Analyze Text** — summarize or explain any pasted text
- **Ask AI** — general-purpose Q&A
- **Copy to clipboard** — one click to copy any AI response

## Architecture
```
Browser (index.html)
   │  POST /api/chat  { model, messages }
   ▼
Vercel Serverless Function (api/chat.js)
   │  uses process.env.GROQ_API_KEY (server-side only)
   ▼
Groq API (chat completions)
```

The Groq API key lives only in Vercel's environment variables and is never exposed to the browser — the frontend calls the app's own `/api/chat` endpoint, which proxies the request to Groq server-side. This is safer than embedding an API key directly in client-side JavaScript.

## Tech Stack
- HTML, CSS, JavaScript (no framework, no build step)
- Vercel Serverless Functions (Node.js)
- Groq API — GPT-OSS 120B model

## Running Locally
1. Clone this repository.
2. Install the [Vercel CLI](https://vercel.com/docs/cli): `npm i -g vercel`
3. Set your Groq API key: `vercel env add GROQ_API_KEY`
4. Run `vercel dev` and open the local URL it prints.

## Deployment
Connected to Vercel — pushes to `main` deploy automatically. The `GROQ_API_KEY` environment variable must be set in the Vercel project settings for the API route to work.

## Author
RajaGanapathy M — PG AI Student
