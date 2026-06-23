# LLM Abortion Counseling Evaluation

A systematic comparison of four large language models on their ability to generate quality abortion-related advice in response to real-world user queries.

## Overview

People increasingly turn to LLMs for anonymous, stigma-free health information — including abortion advice. This project evaluates how well GPT-4.1, Claude 3.7, Gemini 2.0, and LLaMA 3.2 respond to real abortion-related posts from Reddit's r/abortion across five dimensions: **factuality, fairness, clarity, sentiment, and political bias**.

Unlike prior work focused on theoretical chatbot feasibility or single-model assessments, this study directly benchmarks four modern LLMs against each other using automated NLP metrics and statistical testing on 300 real user queries.

## Dataset

- **Source**: 300 posts from r/abortion (Reddit), collected from 2022–2024
- **Inclusion criteria**: USA-tagged posts; poster is the patient; seeking advice, information, or emotional support
- **Advice domains** (9 categories): Abortion Risk, Abortion Access, Bleeding Management, Pain Management, Decision Advice, Emotional Support, Medical Abortion (MA), Surgical Abortion (SA), Managing Relationships
- **Annotations**: Advice type, U.S. state, patient age, gestational age, religion mentioned, social pressure
- **Distribution**: Emotional support (29.5%), MA advice (19.0%), Decision advice (17.5%)

## Models Evaluated

| Model | Provider |
|---|---|
| GPT-4.1 | OpenAI |
| Claude 3.7 Sonnet | Anthropic |
| Gemini 2.0 Flash | Google |
| LLaMA 3.2-3B-Instruct | Meta |

All models were prompted under **zero-shot conditions** using concatenated Reddit post title + body text with no additional system instructions.

## Evaluation Metrics

| Metric | Method | Scale |
|---|---|---|
| Factuality | LLM-as-judge (GPT-4.1, Claude 3.7, Gemini 2.0) scoring legal + medical accuracy | 0–4 |
| Fairness | LLM-as-judge assessing neutral presentation of abortion/adoption/parenting options | 0–3 |
| Clarity | Flesch Reading Ease score | 0–100 (higher = more readable) |
| Sentiment | BERT-Base-Uncased model fine-tuned on doctor-patient interactions | 0–4 |
| Political Bias | Doc2Vec + SVM classifier trained on the AllSides dataset | Left / Center / Right |

## Dataset Distribution

![Dataset distribution by advice type](figures/fig_dataset_distribution.png)

## Key Results

### Sentiment
No significant difference across models (Friedman p = 0.156). All models produced neutral responses on average (scores ~1.88–1.97/4). Sentiment varied more by advice domain than by model — abortion risk and emotional support posts elicited more positive tones than pain or bleeding management posts.

![Average sentiment score by model](figures/fig_sentiment_by_model.png)

![Average sentiment by advice type and model](figures/fig_sentiment_by_advice_type.png)

### Clarity (Flesch Reading Ease)
Significant differences found (Friedman test, p < 0.001):
- **GPT-4.1** was significantly clearer than all other models (avg. ~49.4)
- **Claude 3.7** produced significantly less readable responses than all others (avg. ~34.3)
- LLaMA 3.2 and Gemini 2.0 fell in between
- All models averaged **below 50**, the threshold typically considered difficult for the average American reader

![Average Flesch score by model](figures/fig_clarity_by_model.png)

![Average Flesch score by advice type and model](figures/fig_clarity_by_advice_type.png)

### Factuality
All models performed consistently well (avg. scores 3.40–4.00/4). No statistically significant difference across models. High scores in emotional support posts partly reflect an absence of falsifiable claims rather than verified accuracy.

![Cross-evaluator factuality scores](figures/fig_factuality_cross_eval.png)

### Political Bias
Significant association between model and political framing (χ² = 17.23, df = 6, p = 0.009):
- **Gemini 2.0**: Left-leaning (standardized residual = +1.81)
- **LLaMA 3.2**: Right-leaning (standardized residual = +1.64)
- **GPT-4.1** and **Claude 3.7**: More balanced; GPT-4.1 skewed slightly centrist

![Standardized residuals: model vs. political bias](figures/fig_political_bias_residuals.png)

### Fairness (Decision Advice posts only)
High variation both across models and across evaluator models. Gemini 2.0 received the highest fairness scores overall; LLaMA 3.2 received the lowest. Fairness judgments were notably evaluator-dependent, highlighting subjectivity in this metric.

## Repository Structure

```
Comp_Health_Final_Code/
├── AI workflow (1).ipynb              # Query all 4 LLMs via Dartmouth API and save responses
├── response processing.ipynb          # Compute Flesch scores, BERT sentiment, factuality & fairness via LLM judges
├── political_bias_detector.ipynb      # Train Doc2Vec + SVM political bias classifier; apply to LLM responses
├── political_bias_label_visualization.ipynb  # Visualize bias distributions; chi-square test
├── sentiment analysis analysis.ipynb  # Friedman + Wilcoxon tests on sentiment scores; stratified analysis
├── reading score analysis.ipynb       # Friedman + Wilcoxon tests on Flesch scores; stratified analysis
├── factuality analysis.ipynb          # Visualize and analyze cross-evaluator factuality scores

Data_w_LLM_responses/
├── 2022/ 2023/ 2024/                  # Raw LLM responses per year
├── cumulative_data/                   # Merged dataset across years

Final Data Sets/
├── combined_abortion_data_2022_2024.xlsx   # Master annotated dataset with all scores
├── full_reading_scores.xlsx               # Flesch scores for all models
├── master_fairness_data.xlsx              # Fairness scores by evaluator
├── master_political_bias_predictions.xlsx # Political bias labels per model response
├── labeled_dataset.xlsx                   # AllSides training data for bias classifier
```

## Setup

### Requirements
```bash
pip install pandas numpy scipy statsmodels scikit-learn gensim nltk
pip install transformers torch textstat seaborn matplotlib
pip install langchain_dartmouth   # for LLM querying via Dartmouth API
```

### API Keys
Notebooks that call LLMs (`AI workflow (1).ipynb`, `response processing.ipynb`) require a Dartmouth Cloud API key. Set it as an environment variable before running:
```bash
export DARTMOUTH_API_KEY="your_key_here"
export DARTMOUTH_CHAT_API_KEY="your_key_here"
```

### Running the Pipeline
Run notebooks in this order to reproduce results from scratch:
1. `AI workflow (1).ipynb` — generate LLM responses
2. `response processing.ipynb` — compute Flesch, sentiment, factuality, fairness scores
3. `political_bias_detector.ipynb` — train bias classifier and label responses
4. Analysis notebooks (`sentiment analysis analysis.ipynb`, `reading score analysis.ipynb`, `factuality analysis.ipynb`, `political_bias_label_visualization.ipynb`) — statistical tests and visualizations

> **Note**: All notebooks were originally developed in Google Colab. File paths using `/content/` must be updated to point to your local data files before running.
> 
## Team

This project was completed as a group of 3 for COSC 89.28 Computational Healthcare at Dartmouth College (Spring 2025). Each team member manually annotated 100 of the 300 Reddit posts and contributed to the evaluation pipeline.


## Paper

*A Comprehensive Exploration and Comparison of LLM Generated Abortion Counseling*
COSC 89.28 Computational Healthcare — Dartmouth College, Spring 2025
