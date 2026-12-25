# ResearchMind AI Research Agent

ResearchMind is a Streamlit app that researches a topic with web search and page scraping, writes a structured report, and then critiques the result. It uses Google Gemini through LangChain and Tavily for web search.

## Features

- Searches the web for recent, relevant sources
- Scrapes a selected source for deeper context
- Produces a structured research report
- Provides a separate critique with strengths and improvement suggestions
- Includes a polished Streamlit interface

## Prerequisites

- Python 3.10 or newer
- A Google Gemini API key
- A Tavily API key

## Setup

1. Clone the repository and enter its folder.
2. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

4. Copy the environment template and add your own keys:

   ```powershell
   Copy-Item .env.example .env
   ```

   Set `GEMINI_API_KEY` and `TAVILY_API_KEY` in `.env`. Never commit this file.

## Run locally

```powershell
streamlit run app.py
```

The app will be available at the local URL shown by Streamlit, typically `http://localhost:8501`.

## Project structure

```text
app.py        Streamlit user interface
agents.py     Gemini-powered search, reader, writer, and critic agents
tools.py      Tavily search and web-scraping tools
pipeline.py   Command-line research pipeline
```

## Security

`.env` is intentionally ignored by Git. Use `.env.example` as the safe, committed template and supply your own API keys locally or through your hosting provider's secret manager.

## License

No license has been specified yet. Add one before accepting external contributions or reuse.
