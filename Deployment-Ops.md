# Deployment & Operations

This guide covers how to manage the live environment, handle secrets, and deploy updates.

## 1. Hosting Architecture

* **Frontend:** Hosted on **GitHub Pages**.
    * **URL:** `https://phia-francis.github.io/nesta-signal-scout/`
    * **Deploy Trigger:** Automatic. Any commit pushed to the `main` branch triggers a GitHub Action to rebuild the site.
    * **Latency:** Changes typically take 1–2 minutes to appear live.

* **Backend:** Hosted on **Render** as a Web Service.
    * **URL:** `https://nesta-signal-backend.onrender.com`
    * **Service Name:** `nesta-signal-backend`
    * **Runtime:** Python 3.10+

## 2. Managing Secrets (Environment Variables)

**CRITICAL:** Never commit API keys to GitHub. All keys are managed via the Render Dashboard.

To update keys:
1.  Go to **Render Dashboard** > Select Service.
2.  Click **Environment**.
3.  Add/Edit the following keys:

| Key | Value Description |
| :--- | :--- |
| `OPENAI_API_KEY` | Your paid OpenAI API Key (starts with `sk-`). Required for GPT-4o. |
| `Google Search_API_KEY` | Google Programmable Search Engine API Key. |
| `Google Search_CX` | The Custom Search Engine ID (CX). |
| `GOOGLE_CREDENTIALS` | **Important:** This must be the **entire content** of your Google Service Account JSON file, pasted as a single string. |
| `SHEET_ID` | The ID of the Google Sheet (found in the URL between `/d/` and `/edit`). |

## 3. Backend Health Checks

The Render platform pings the backend every few seconds to ensure it is alive.
* **The Route:** `HEAD /`
* **Code Location:** `app/main.py`
* **Warning:** Do **not** remove the `@app.head("/")` route. If you do, Render will receive a `405 Method Not Allowed`, assume the server has crashed, and restart it in an infinite loop.

## 4. Logs & Monitoring

If the frontend says "Connection Failed":
1.  Open Render Dashboard.
2.  Click **Logs**.
3.  Check for python errors (tracebacks).
    * *Common:* `gspread.exceptions.APIError` (Google Sheet permission issue).
    * *Common:* `openai.RateLimitError` (Credit balance exhausted).