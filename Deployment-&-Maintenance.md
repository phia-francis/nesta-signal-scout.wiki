### Hosting Providers

* **Backend**: [Render.com](https://render.com/) (Service Name: nesta-signal-scout)

* **Frontend**: GitHub Pages (Settings -> Pages -> Branch: main)

***

### Environment Variables (Secrets)

These must be configured in the Render Dashboard (not in code):

* OPENAI_API_KEY: For intelligence.

* ASSISTANT_ID: The ID of the specific OpenAI Assistant.

* Google Search_KEY: For web searching.

* Google Search_CX: The Search Engine ID.

* GOOGLE_CREDENTIALS: The full JSON content of the Service Account key.

***

### How to Update

1. **Code Changes**: Push changes to the main branch on GitHub.

2. **Backend**: Render will automatically detect the push and redeploy (approx. 2 mins).

3. **Frontend**: GitHub Pages will automatically refresh (approx. 1 min).