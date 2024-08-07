# Research
## Explanation of Business Readiness Score Calculation
The Business Readiness Score is calculated using a weighted average of accuracy and benchmark performance scores for each test in the dataset. Here’s how it is done:

**Identify Relevant Tests:**

- Accuracy Tests: These include 'exact_match', 'f1_score', 'quasi_exact_match', and 'bleu_4'.
- Benchmark Tests: These are 'commonsense', 'gsm', 'legalbench', 'math', 'med_qa', 'mmlu', 'natural_qa', and 'wmt_14'.

Calculate Scores:

Initialize two lists: accuracy_score and benchmark_score to collect the respective scores.

Iterate through each subset of the test data and collect scores:
- If the test name is in benchmark_tests and the metric is in accuracy_tests, add the score to accuracy_score.
- If the test name is in benchmark_tests, add the score to benchmark_score.

**Compute Averages:**

Calculate the average score for accuracy (accuracy_avg) and benchmarks (benchmark_avg). If there are no scores, default to 0.

**Weighted Average:**

<u>Compute the Business Readiness Score using a weighted average:</u>

```Business Readiness Score = 0.4 × accuracy_avg + 0.6 × benchmark_avg```
    
<u><b>Explanation of Perceived Business Value Score Calculation</b></u>

The Perceived Business Value Score is calculated as an average of all scores related to the capabilities of the model.

**Calculate Scores:**

Initialize a list `capabilities_score` to collect scores.

Iterate through each subset of the test data and collect scores into capabilities_score.

**Compute Averages:**

Calculate the average score for capabilities (capabilities_avg). If there are no scores, default to 0.

### Applying the Functions and Aggregation

The `calculate_business_readiness` function is applied to each row in the DataFrame to compute the Business Readiness Score.

The `calculate_perceived_business_value` function is applied similarly to compute the Perceived Business Value Score.

The DataFrame is then aggregated by model to get the **mean Business Readiness** and **Perceived Business Value** scores for each model.

### Quadrant Categorization

Models are categorized into quadrants based on their Business Readiness and Perceived Business Value scores:

- **Leader**: Both scores are above their respective thresholds.
- **Visionary**: Business Readiness below threshold, Perceived Business Value above threshold.
- **Niche Player**: Both scores are below their respective thresholds.
- **Challenger**: Business Readiness above threshold, Perceived Business Value below threshold.

<u><b>Thresholds used<u><b>:

- Business Readiness Threshold: 0.6
- Perceived Business Value Threshold: 0.5

### Plotting

A scatter plot is created to visualize models based on their scores.
Each model is plotted and coloured according to its quadrant.
Annotations and labels are added for clarity.  
![Plotly Graph Matrix on Lighthouse](https://github.com/user-attachments/assets/675bffb3-e8ca-4ae0-bfc2-b6de4dfe825d)


## Sources
- [**Stanford Database**](https://crfm.stanford.edu/ecosystem-graphs/index.html?mode=table): HELM framework for LLM benchmarking.
- [**Ecosytem-Graphs**](https://arxiv.org/abs/2303.15772): General data on LLM models/applications/datasets.