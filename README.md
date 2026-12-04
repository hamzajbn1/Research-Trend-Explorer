# Research Trend Explorer

Research Trend Explorer is a computer science senior project for exploring how research on a specific relationship changes over time. Choose two concepts and a relationship, such as **Machine Learning → Uses a technique → Random Forest**, to see when papers supporting that connection were published.

The app uses the [Computer Science Knowledge Graph (CS-KG)](https://w3id.org/cskg) to find the relationship and its supporting paper references. It uses [OpenAlex](https://openalex.org/) to retrieve publication metadata for those papers.

## What you can do

| Page | Features |
| --- | --- |
| **Overview** | Select two concepts and a directed relationship. View publication trends, leading venues, author-affiliation countries, and top-cited supporting papers when metadata is available. Request an AI explanation for an individual chart. |
| **AI Assistant** | Research a relationship in plain English, ask follow-up questions, and narrow a saved result to a year range. Review progress, resolve ambiguous concepts, and revisit saved chats and results. |

## How the three agents work

| Agent | Role |
| --- | --- |
| [**Agent 1 · Assistant coordinator**](src/agent1/assistant_agent.py) | Uses a LangGraph decide–execute loop to choose the next action. It can ask for clarification, run new research, load or filter results from the current chat, and call Agent 3. |
| [**Agent 2 · Research pipeline**](src/agent2/research_agent.py) | Resolves concepts, checks the directed CS-KG relationship, retrieves supporting references and OpenAlex metadata, counts distinct papers by publication year, and validates the result. The pipeline uses LangGraph and runs without an LLM. |
| [**Agent 3 · Chart and explanation**](src/agent3/explanation_agent.py) | Checks the research result, prepares a chart from its annual counts, and uses the selected LLM provider to explain the data or answer a follow-up question. It also explains Overview charts on request. |

The **Overview** queries CS-KG and OpenAlex through Flask. Python computes the statistics, Chart.js renders them, and Agent 3 explains individual charts on request.

In the **AI Assistant**, Agent 1 calls Agent 2 for new research. Agent 2 resolves the concepts, checks the relationship, retrieves supporting references, fetches publication years from OpenAlex, aggregates the results, and validates the counts and coverage. It can retry the affected metadata or aggregation stage once when validation finds a repairable issue. Counts that fail validation are withheld.

On a usable result, Agent 1 saves it to the current chat and calls Agent 3 for a chart or explanation. A follow-up can reuse or narrow a saved result. Chats and results are stored locally in SQLite.

## What the statistics measure

| Statistic | How it is calculated |
| --- | --- |
| **Publication trend** | Counts distinct supporting papers with a usable publication year. The Overview groups longer time spans into two- or five-year periods. The Assistant uses annual counts for the requested scope. |
| **Top publication venues** | Ranks up to five primary publication venues by their number of supporting papers. |
| **Top affiliation countries** | Ranks up to five countries by supporting papers with an author affiliation there. Each paper contributes once per represented country and can contribute to multiple countries. |
| **Most-cited supporting papers** | Ranks up to five individual papers by their OpenAlex citation counts at retrieval time. |

All four views use papers linked to the selected directed relationship in CS-KG. Missing metadata can leave out papers or make the displayed counts partial. In the Assistant, an unknown annual count is shown separately from zero observed papers.

## Run locally

Use **Python 3.12** and **Node.js 24** to match the tested setup. Install Git and npm, and make sure the backend can reach CS-KG and OpenAlex. AI Assistant and AI chart explanations require a Gemini or Groq API key.

### 1. Clone and install

```bash
git clone https://github.com/hamzajbn1/Research-Trend-Explorer.git
cd Research-Trend-Explorer
npm ci
```

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

**macOS or Linux**

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cp .env.example .env
```

### 2. Configure the backend

Open the `.env` file you copied from [`.env.example`](.env.example) and set `GEMINI_API_KEY`, `GROQ_API_KEY`, or both. The example file lists the model names and provider timeouts. In the Assistant, **Auto** tries Gemini first and falls back to Groq for supported failures, including timeouts, quota limits, or a missing Gemini key. With only one key, you can select that provider directly.

The backend reads `OPENALEX_API_KEY` and `CSKG_ENDPOINT` from the process environment. Set `OPENALEX_API_KEY` in the terminal running Flask if you use an [OpenAlex API key](https://help.openalex.org/api/authentication/). Set `CSKG_ENDPOINT` there if you need to override the built-in SPARQL endpoint. Keep API keys out of Git and out of `VITE_` variables.

```powershell
# Windows PowerShell
$env:OPENALEX_API_KEY = "your-openalex-key"
.\.venv\Scripts\python.exe src\app.py
```

```bash
# macOS or Linux
export OPENALEX_API_KEY="your-openalex-key"
.venv/bin/python src/app.py
```

Skip the OpenAlex key assignment if you are running without one. Flask listens at `http://127.0.0.1:5000`.

### 3. Start the frontend

Open a second terminal in the repository root.

```bash
npm run dev
```

Open the local URL printed by Vite, typically [http://localhost:5173](http://localhost:5173). Vite forwards `/api` requests to Flask.

This setup is for local development. Keep credentials and the SQLite database private. AI requests send relevant prompt and research context to the selected model provider.

## Try it

1. In **Overview**, select **Machine Learning**, **Uses a technique**, and **Random Forest**, then select **Show trend**.
2. In **AI Assistant**, ask “Research machine learning using random forest.”
3. In the same chat, ask “Which year had the most supporting papers?” or “Show this result for 2015–2018.” A date range beyond a saved result’s scope requires a new research run.

## Assistant scope

The Assistant focuses on individual relationships and follow-up questions about the current chat’s results. Cross-result comparisons, general web search, and full-text paper analysis are outside its scope.

## Repository layout

| Path | Contents |
| --- | --- |
| [`src/app.py`](src/app.py) | Flask app and Overview routes |
| [`src/pages/`](src/pages/) and [`src/components/`](src/components/) | React pages and chart components |
| [`src/agent1/`](src/agent1/), [`src/agent2/`](src/agent2/), and [`src/agent3/`](src/agent3/) | Assistant coordination, research, and explanations |
| [`src/shared/`](src/shared/) | CS-KG and OpenAlex access, data processing, and SQLite storage |
| [`src/ai_connection/`](src/ai_connection/) | Gemini and Groq clients and provider selection |

**Stack** · React, Vite, Chart.js, Python, Flask, LangGraph, SQLite, SPARQL, Gemini, and Groq.
