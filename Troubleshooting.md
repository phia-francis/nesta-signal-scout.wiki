# Troubleshooting Guide

A list of common issues and how to resolve them.

## 1. "Server is Asleep" / Initial Loading Delay
* **Symptom:** The first time you open the page, it spins for 50+ seconds.
* **Cause:** We are likely using the Render **Free Tier**. The server "spins down" after 15 minutes of inactivity.
* **Fix:** Wait. The frontend automatically pings the server to wake it up. If upgrading to a **Paid Render Plan** ($7/month), this delay disappears completely.

## 2. Scan Returns "No Novel Trends Found"
* **Symptom:** You ran a scan, but the result was 0 signals.
* **Cause:** The "Novelty Filter" is doing its job.
    * The agent found articles, but they were either **too old** (older than 12 months) or **irrelevant** (score < 6/10).
* **Fix:**
    * Try a broader query.
    * Check `app/services/scan_logic.py`. You can lower the `MIN_RELEVANCE_SCORE` threshold if you want to see weaker signals.

## 3. Database Updates Failing
* **Symptom:** You click "Keep" (Accept) in Triage, but the Google Sheet doesn't update.
* **Cause:** Usually a Google Permissions issue.
* **Fix:**
    1.  Open the Google Sheet.
    2.  Click **Share**.
    3.  Ensure the **Service Account Email** (e.g., `signal-scout@...iam.gserviceaccount.com`) is listed as an **Editor**.

## 4. Frontend Buttons Not Working
* **Symptom:** You click "Network View" or "Mini Radar" and nothing happens.
* **Cause:** Often a browser cache issue after a deployment.
* **Fix:** Perform a "Hard Refresh" (`Ctrl + Shift + R` or `Cmd + Shift + R`) to clear the cached JavaScript files.

## 5. Deployment Error: "Build Failed"
* **Symptom:** GitHub Actions or Render logs show a build failure.
* **Cause:** Usually a dependency mismatch.
* **Fix:** Check `requirements.txt`. Ensure all packages have pinned versions (e.g., `openai==1.10.0` not just `openai`).