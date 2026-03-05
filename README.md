<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/9dfe6748-c354-4ec0-b64a-f019e48cb371

## Run Locally

**Prerequisites:**  Node.js

1. Install dependencies: `npm install`
2. Create `.env.local` and set `OPENAI_API_KEY` (used by the backend `/api/chat` only).
3. Run the app:
   - **With API (recommended):** `npx vercel dev` — serves both the app and `/api/chat` so AI chat works.
   - **Frontend only:** `npm run dev` — AI chat will fail unless you use a proxy to your deployed API.

## Deploy on Vercel

1. Deploy the project to Vercel (Git or `vercel` CLI).
2. In Vercel: **Project → Settings → Environment Variables**, add `OPENAI_API_KEY` with your OpenAI API key.
3. Redeploy if the variable was added after the first deploy.
