# Text AI Toolkit

A completely serverless, client-side application that leverages the Google Gemini API to aggressively humanize AI-generated text to bypass enterprise AI detectors (like Copyleaks and ZeroGPT), and structurally analyze and improve human writing.

## Features
- **Deep Humanize:** Bypasses AI detectors using extreme perplexity/burstiness modification via a custom LLM prompt.
- **Analyze & Improve:** Acts as an expert editor to summarize text intent, highlight specific grammatical issues, and provide a polished rewrite.
- **BYOK (Bring Your Own Key):** Users securely provide their own free Google Gemini API key to power the logic locally in their browser. No backend server required.
- **Dynamic Model Fallback:** Automatically fetches the user's available model access tier and loops through available models until a successful generation is made, ensuring zero deprecation errors.

## How to Deploy on Vercel

Since this application is a static, single-page HTML file that requires zero backend configuration or build steps, deploying it to Vercel takes less than 60 seconds.

### Option 1: Vercel CLI (Fastest)
If you have the Vercel CLI installed:
1. Open your terminal in this directory (`text_analyzer`).
2. Run the command: `vercel`
3. Follow the quick prompts to link the project.
4. Run `vercel --prod` to deploy it to a live URL.

### Option 2: Vercel Dashboard (Drag and Drop)
If you prefer not to use the terminal or GitHub:
1. Go to [Vercel.com](https://vercel.com/) and log in.
2. In your dashboard, click **Add New** > **Project**.
3. Under the "Import Git Repository" section, look for the text that says **"Or, deploy a folder"**.
4. Simply drag and drop this entire `text_analyzer` folder from your computer into that box.
5. Vercel will instantly upload it and give you a live production URL!

### Option 3: GitHub Integration
1. Push this folder to a new public or private repository on GitHub.
2. Go to [Vercel.com](https://vercel.com/) and click **Add New** > **Project**.
3. Connect your GitHub account and select your new repository.
4. Click **Deploy**. Vercel will now automatically redeploy the site anytime you push code changes to GitHub.

## Security Note
The Gemini API key provided by the user is *never* sent to a third-party backend. It is stored securely inside the user's own browser `localStorage` and sent directly to Google's API endpoints via client-side `fetch()`.
