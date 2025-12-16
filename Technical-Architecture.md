### Stack Overview

* **Frontend**: HTML5, Vanilla JS, Tailwind CSS (Hosted on GitHub Pages).

* **Backend**: Python FastAPI (Hosted on Render).

* **Database**: Google Sheets (via gspread API).

* **Intelligence**: OpenAI gpt-4o (via Assistants API).

* **Search**: Google Custom Search JSON API.


***


### Data Flow Diagram

[User] -> [Frontend (Index.html)] -> [Backend API (/api/chat)]
                                          |
                                          v
                                   [OpenAI Assistant]
                                          |
                                          v
                                [Tool Call: Google Search] -> [Live Web]
                                          |
                                          v
                                [Return: Structured JSON]
                                          |
                                          v
                                   [Frontend Renders Cards]
                                          |
                                   [User Clicks Save] -> [Google Sheet]


***

### Key Files

* **main.py**: The backend server. Handles API requests, prompts OpenAI, and manages database connections.

* **index.html**: The frontend UI. Handles animations, color logic, and displaying data.

* **render.yaml**: Infrastructure-as-Code configuration for deployment.