# User Manual

This guide explains how to use Signal Scout Pro Max effectively for daily scanning operations.

## 1. The Workflow

The system is built around a **"Scan → Triage → Vault"** pipeline.
1.  **Scan:** You ask the Agent to look for a topic.
2.  **Triage:** The Agent presents candidates (unverified signals). You decide what is relevant.
3.  **Vault:** Accepted signals are permanently saved to the central Google Sheet.

## 2. Scanning Modes

### ⚡ Mini Radar
* **Best for:** Rapid environmental scanning. "What is happening with [Topic] this week?"
* **Source Data:** Google Search (News, Blogs, Industry Reports).
* **Output:** A feed of 5-10 individual "Signal Cards".
* **Key Feature:** Checks for **Novelty**. If a signal is older than 1 year or lacks evidence, the Agent automatically discards it.

### 🧠 Deep Dive Research
* **Best for:** In-depth synthesis. "Draft a briefing note on [Topic]."
* **Source Data:** Google Scholar, OpenAlex (Academic), and reputable Policy Papers.
* **Output:** A single **Master Research Card** containing:
    * **Executive Summary:** A high-level overview.
    * **Strategic Implications:** Why this matters to Nesta's missions.
    * **Future Outlook (2030):** Speculative scenarios based on the data.

## 3. The Visualisation (Network Graph)

The **Network View** is not just a pretty picture; it is a tool for finding connections.
* **Nodes (Circles):** Represent individual signals.
* **Edges (Lines):** Connect signals that share similar themes or keywords.
* **Clusters:** Groups of nodes often indicate a strong emerging narrative.
    * *Tip:* Use the mouse to drag nodes around. Pulling a node "out" of a cluster can help you see which other nodes it is tethered to.

## 4. Governance (The Triage Queue)

**Crucial Rule:** No AI-generated data enters the permanent database without your approval.

1.  Click the **Inbox Icon** (top right) to open the Triage Queue.
2.  Review the Signal Card presented.
3.  **Action Buttons:**
    * **Keep (Green):** Saves the signal to the Vault with status `Accepted`. Use this for high-quality signals.
    * **Archive (Red):** Saves the signal with status `Rejected`. *Why save rejected signals?* To train the system over time and audit what we decided to ignore.
    * **Reasoning Box:** (Optional) Add a note explaining your decision (e.g., "Too generic," or "Relevant to Healthy Life mission").