# agentic-ai-sql-analyst
. It has the code with real outputs and two charts: revenue by category, and revenue by month with a category bar chart.
# 🤖 Agentic AI Data Analyst

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-SQL-FFC107)
![LLM](https://img.shields.io/badge/LLM-tool--calling-7C3AED)
![Guardrails](https://img.shields.io/badge/SQL-read--only-brightgreen)

An AI agent that answers business questions by choosing tools: inspect a table, run SQL, draw a chart. 🛡️

> 📌 Synthetic practice data. The offline demo uses a scripted plan (not an AI); the live LLM mode needs your own API key.

## 🎯 Question
Which categories earn the most revenue, and how does revenue move by month?

## 🔧 How it works
1. 🧠 The brain reads the question and picks a tool.
2. 🛠️ Python runs the tool: `describe_table`, `run_sql` or `make_chart`.
3. 🔁 The result goes back to the brain, and the loop repeats until a final answer.

## 🛡️ Guardrails
- Read-only SELECT queries only (`DROP` and `DELETE` are refused)
- Results capped at 50 rows
- Maximum 8 steps
- SQL errors go back to the brain so it can fix the query

## 📈 Results (offline run)
- ✅ The agent recovered from a deliberate SQL typo
- 🥇 Beauty is the top category (Rs.106.8M delivered revenue)
- 🔍 Its numbers match my PySpark project exactly

## 📁 Files
- 📓 `Agentic_AI_Analyst_with_charts.ipynb`: notebook with outputs and charts
- 📄 `Agentic_AI_Analyst_Code_and_Charts.pdf`: the same as a PDF
- 🗃️ `sales_clean.csv`: 60,000 synthetic orders

## ▶️ Run it
```
pip install duckdb matplotlib pandas jupyter
jupyter notebook Agentic_AI_Analyst_with_charts.ipynb
```
Live LLM mode: `pip install anthropic`, set `ANTHROPIC_API_KEY`, then use `AnthropicBrain()`. 🔑 Never commit your API key.

## ⚠️ Limitations
- Live mode is not verified by the author yet (update this line after you test it)
- One table, and no evaluation set of questions
- An LLM can write plausible but wrong SQL, so verify its numbers
