# GitHub Activity Analysis with Local Llama 3.2

Analytics dashboard and notebook exploring GitHub commit behavior using statistical summaries, KMeans clustering, Prophet forecasting, and local LLM inference via Ollama.

Demo video: https://youtu.be/PS68LHQ5WOU

## What It Does

1. Explores commit history and repository metadata (`commits.csv` and `repos.csv`) for `umeshrai01`.
2. Segments commit sessions using KMeans clustering on commit hour and commit message length.
3. Forecasts daily commit volume over a 14 day horizon using Prophet.
4. Runs local `llama3.2` inference through Ollama (`llm_helper.py`) to interpret metrics, commit sentiment, naming patterns, and cluster behavior without external API calls.

## Project Files

1. `app.py`: Five section Streamlit dashboard covering Overview, Statistical Analysis, Text Analysis, Code Analysis, and Predictive Insights.
2. `llm_helper.py`: Ollama chat helpers and prompt templates for commit and repository insights.
3. `github_analysis.ipynb`: Exploratory notebook with clustering, time series analysis, and visualizations.
4. `Prompts.md`: Prompt variants used during LLM evaluation.
5. `update_report.py` and `technical_report.pdf`: Local benchmark comparison notes between `llama3` and `llama3.2`.

## Setup

```bash
git clone https://github.com/umeshrai01/neul_project.git
cd neul_project
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Install Ollama from https://ollama.com/download, pull the model, and start Streamlit:

```bash
ollama pull llama3.2
streamlit run app.py
```

Open `http://localhost:8501` in a browser.
