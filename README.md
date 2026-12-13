# LLM Cost-vs-Performance Analytics

**Finding the Best-Value AI Model for Businesses**

A multi-source analytics project that compares selected Large Language Models (LLMs) using popularity, API pricing, response speed, and context-window capacity. The goal is to support business-oriented model selection rather than choosing a model based on price or popularity alone.

## Project objectives

- Explore AI model popularity using Hugging Face downloads, likes, and trending scores.
- Compare input and output API pricing.
- Analyze response performance using Time to First Token (TTFT) and output tokens per second.
- Compare model context-window capacities.
- Combine cost and performance indicators to identify models that may suit different business requirements.

## Data sources and technologies

**Data sources**
- [Hugging Face Models API](https://huggingface.co/docs/hub/en/api)
- [OpenRouter](https://openrouter.ai/)
- [Artificial Analysis](https://artificialanalysis.ai/)

**Tools and technologies**
- Python, Jupyter Notebook / Google Colab
- Pandas, Requests, Matplotlib, Seaborn
- TiDB Cloud and SQL
- Power BI

## Repository contents

| File | Description |
|---|---|
| `AI_Model_Cost_Performance_Analytics.ipynb` | Python workflow for data collection, cleaning, EDA, data integration, SQL storage/querying, and cost-performance analysis |
| `LLM_Cost_Performance_Analytics.pbix` | Power BI report/dashboard |

## Analysis workflow

1. Collect model metadata from Hugging Face.
2. Explore model categories and popularity indicators.
3. Select text-generation models for the LLM-focused analysis.
4. Retrieve and compare model pricing information from OpenRouter.
5. Assemble performance and context-window information from Artificial Analysis.
6. Clean and integrate the selected model data.
7. Store and query the integrated records in TiDB Cloud using SQL.
8. Compare estimated API cost, TTFT, output speed, and context-window capacity.
9. Derive business-oriented comparisons for cost-sensitive, latency-sensitive, high-throughput, and large-context use cases.
10. Present analytical results in Python visualizations and Power BI.

## Cost calculation

The notebook estimates a comparison scenario using **1 million input tokens and 1 million output tokens**:

`Estimated total cost = input cost + output cost`

Prices are compared in USD per million tokens. Actual expenditure depends on the application's real input/output token mix, provider pricing, model version, and usage pattern.

## Key findings recorded in the notebook

The notebook's conclusions report that:
- Meta Llama 3.1 8B Instruct had the lowest estimated total cost in the selected comparison scenario ($0.13).
- LiquidAI LFM3-1.7B had the highest recorded output generation speed (283 tokens/second).
- Meta Llama 3.1 8B Instruct had the lowest recorded TTFT (1.39 seconds).
- DeepSeek V4 Flash 0423 had the largest recorded context length (1,048,576 tokens).

These are findings from the selected dataset and measurements in this project, not universal or current rankings. Pricing and performance can change over time.

## Running the notebook

The notebook was developed for Google Colab. To reproduce the workflow:

1. Open the notebook in Google Colab.
2. Install the required Python packages if they are not already available.
3. Provide the input CSV files referenced in the notebook (including the Hugging Face raw export and the intermediate model information, pricing, and performance CSV files), or adapt the notebook to regenerate them from the source APIs.
4. Configure TiDB Cloud connection details as Colab Secrets:
   - `TIDB_HOST`
   - `TIDB_USER`
   - `TIDB_PASSWORD`
   - `TIDB_PORT`
5. Provide the TiDB CA certificate at the path expected by the notebook, or update the connection code to match your environment.
6. Run the notebook cells in order.

### Python packages

The notebook uses:
- `pandas`
- `requests`
- `matplotlib`
- `seaborn`
- `mysql-connector-python`

Google Colab provides the `google.colab` utilities used in the notebook. If running outside Colab, replace those utilities with local file handling and environment-variable based secret management.

## Reproducibility and data notes

The notebook references intermediate CSV files and a TiDB Cloud connection. Those external inputs and credentials are not included in this repository. Do not commit passwords, API keys, database credentials, private certificates, or other secrets.

The model list is a selected sample (11 models in the notebook's final analysis). The notebook also documents limitations such as restricted sample size, unavailable performance measurements for a selected model, and differences in benchmark conditions.

## Dashboard

Open `LLM_Cost_Performance_Analytics.pbix` using Microsoft Power BI Desktop to explore the dashboard.

## Disclaimer

This project is an educational analytics study. Model pricing, benchmark results, availability, and context limits may change. Verify current provider documentation and benchmark conditions before making purchasing or production decisions.
