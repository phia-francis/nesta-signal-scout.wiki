# Data Schema & Persistence

The **Signal Vault** is the central brain of the system. It is a Google Sheet (V2 Schema) that acts as a permanent record of all accepted signals and research output.

## The "Strict Append" Philosophy

To ensure data integrity and a complete audit trail:
1.  **Append Only:** The system **never overwrites** rows based on URL matching.
2.  **History:** If a signal re-appears in a scan 6 months later, it is added as a new row. This allows us to track *when* a signal resurfaced.
3.  **Human Verification:** Rows are only added when a user clicks "Keep" (or automatically in specific batch modes if configured).

## V2 Column Mapping

The backend code (`app/services/sheet_svc.py`) maps data to these specific column indices (0-based).

| Index | Column Name | Description | Source |
| :--- | :--- | :--- | :--- |
| **0** | `Timestamp` | Date & Time of scan/save. | System |
| **1** | `Mode` | `Radar` (List) or `Deep Dive` (Synthesis). | System |
| **2** | `Mission` | e.g., "A Sustainable Future", "Healthy Life". | User Input |
| **3** | `Title` | Headline of the signal. | AI Generated |
| **4** | `URL` | Link to the source (or `scout.eto.tech` ID). | AI Generated |
| **5** | `Summary` | The core analysis text or executive summary. | AI Generated |
| **6** | `Typology` | e.g., `Trend`, `Technology`, `Weak Signal`. | AI Generated |
| **7** | `Score_Activity` | (0-10) Volume of discussion. | AI Scored |
| **8** | `Score_Attention` | (0-10) Growth rate. | AI Scored |
| **9** | `Source` | e.g., `Web`, `OpenAlex`, `GtR`. | System |
| **11** | `User_Status` | `New` (Generated), `Accepted` (Saved), `Rejected`. | User Action |
| **12** | `Narrative_Group` | Thematic cluster name (for Network Graph). | AI Clustering |
| **13** | `Source_Date` | The publication date of the original article. | AI Extracted |
| **14** | `User_Comment` | Analyst reasoning notes added during triage. | User Input |

## Managing the Sheet

* **Do not change column order:** The Python code relies on specific indices (e.g., Column 11 for Status). If you insert a column in the middle, the sync will break.
* **Adding Columns:** You may safely add new columns **after** Column 14.
* **Filtering:** You can use standard Google Sheets filters (Data > Create a filter) to view only "Accepted" signals or filter by "Mission".