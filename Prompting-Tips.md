# Prompting Tips

Signal Scout Pro Max uses an advanced "Chain of Thought" process to expand your initial query into multiple search terms. However, the quality of the input determines the quality of the output.

## 1. The Golden Rule: Specificity

Avoid generic single words. The agent needs context to differentiate between a general topic and a specific emerging trend.

| Bad Prompt | Good Prompt | Why? |
| :--- | :--- | :--- |
| "AI" | "Generative AI applications in UK healthcare" | "AI" is too broad; the agent will drown in noise. |
| "Climate" | "Community-led climate adaptation strategies in cities" | Adds the *actor* (Community) and *location* (Cities). |
| "Food" | "Novel plant-based proteins and precision fermentation" | Targets specific technologies. |

## 2. Using "Lenses"

You can guide the agent's focus by explicitly mentioning the "lens" you want it to apply in your query text.

* **Technological:** "Emerging **technologies** for battery recycling."
* **Social:** "Changing **consumer behaviours** regarding fast fashion."
* **Policy:** "**Regulatory shifts** impacting the gig economy in Europe."

## 3. Optimising for Scanning Modes

### For Mini Radar (Broad Scan)
* **Goal:** Cast a wide net for recent news.
* **Prompt Style:** "New developments in [Topic]" or "Startups working on [Problem]."
* **Example:** "New startups using AI for personalised nutrition."

### For Deep Dive (Synthesis)
* **Goal:** Create a structured briefing paper.
* **Prompt Style:** Frame it as a research question.
* **Example:** "What are the long-term implications of synthetic biology on the agricultural supply chain?"

## 4. Understanding Auto-Expansion

When you submit a query like *"Green Energy"*, the backend (in `keywords.py`) automatically generates related search terms to ensure coverage.

* *Your Query:* "Green Energy"
* *Agent Expands to:* "Green Energy innovation", "Green Energy investment trends", "Green Energy policy UK", "Renewable energy breakthroughs 2026".

**Tip:** You do not need to manually run five different searches for synonyms; the agent does this for you.