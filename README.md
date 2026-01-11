# 📰 News Report Crew (CrewAI + Gemini)

A multi-agent AI project built using **CrewAI** that generates a structured **Top 5 News Report** for a given country using **web search (Serper API)** and outputs the final result in **JSON format**.

This project uses:
- **CrewAI** for agent/task orchestration
- **Gemini** as the LLM
- **SerperDevTool** for Google web search
- **Pydantic** for structured JSON output validation

---

## 🚀 Features

✅ Fetches **Top 5 latest news headlines** for a given country  
✅ Extracts for each news item:
- Headline
- URL
- One-paragraph summary
- News agency name

✅ Produces structured JSON output like:

```json
{
  "country": "India",
  "headlines": [
    {
      "headline": "....",
      "url": "....",
      "news_summary": "....",
      "news_agency_name": "...."
    }
  ]
}
