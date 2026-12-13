# LLM Cost-vs-Performance Analytics
### Finding the Best-Value AI Model for Businesses

## About the Project

This project focuses on analyzing and comparing Large Language Models (LLMs) based on their API pricing, response performance, popularity, and context window capacity.

The objective is to identify cost-effective AI models and understand the trade-offs between cost and performance, helping businesses make informed decisions when selecting AI models.

## Objectives

- Analyze the popularity of different AI models.
- Compare input and output token pricing.
- Evaluate model response speed and Time to First Token (TTFT).
- Compare context window capacities.
- Identify models offering the best balance between cost and performance.

## Technologies Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- SQL (TiDB Cloud)
- Power BI
- Google Colab

## Data Sources

- **Hugging Face:** Model information, downloads, likes and trending scores.
- **OpenRouter:** Model API pricing and context window information.
- **Artificial Analysis:** Model response performance measurements.

## Project Workflow

1. Data collection from multiple sources.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Integration of model pricing and performance information.
5. SQL-based data storage and querying using TiDB Cloud.
6. Cost and performance comparison.
7. Data visualization and interactive dashboard development using Power BI.

## Key Findings

The analysis of 11 selected AI models revealed:

- **Lowest Estimated Cost:** Meta Llama 3.1 8B Instruct recorded the lowest estimated total API cost of $0.13 for 1 million input and 1 million output tokens.
- **Highest Output Speed:** LiquidAI LFM3-1.7B achieved an output generation speed of 283 tokens per second.
- **Lowest TTFT:** Meta Llama 3.1 8B Instruct recorded the lowest Time to First Token of 1.39 seconds.
- **Largest Context Window:** DeepSeek V4 Flash 0423 offered a context window of 1 million tokens.
- **Cost vs Performance:** Higher API pricing did not necessarily translate into better response speed.

The findings indicate that different models have different strengths, and model selection should depend on specific business requirements.

## Dashboard Preview

![Power BI Dashboard](screenshots/dashboard_overview.png)

## Limitations

- **Limited Model Selection:** The analysis covers only 11 selected AI models.
- **Data Availability:** Performance measurements were unavailable for one selected model.
- **Limited Benchmark Data:** Comprehensive standardized benchmarks for intelligence, reasoning, accuracy and response quality were not consistently available across the selected models.
- **Performance Variations:** Response speed measurements obtained from external benchmark sources may vary depending on hardware, providers and testing conditions.
- **Dynamic Pricing:** API prices may change over time. The analysis uses pricing information collected during the study.
- **Estimated Usage:** Cost comparisons are based on a hypothetical scenario of 1 million input tokens and 1 million output tokens.

## Project Files

| File | Description |
|---|---|
| AI_Model_Cost_Performance_Analytics.ipynb | Python implementation and analysis |
| AI_Model_Master_Dataset.csv | Final integrated dataset |
| LLM_Cost_Performance_Analytics.pbix | Interactive Power BI dashboard |

## Conclusion

This project demonstrates how data analytics can help evaluate AI models beyond their popularity and pricing.

By comparing API costs, response speed, context capacity and other available indicators, the study provides insights into selecting potentially cost-effective models for different business requirements.

However, identifying the overall best AI model requires further evaluation using standardized quality benchmarks and real-world application workloads.
