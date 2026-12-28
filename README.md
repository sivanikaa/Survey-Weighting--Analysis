# Survey Weighting Analysis

## Project Overview
This project analyses survey responses and compares the distribution of respondents across different blocks with the actual customer distribution.

The objective is to understand sampling imbalance and apply statistical weights to produce more representative survey results.

## Objectives
- Clean survey data and retain complete interviews.
- Calculate block-wise survey response counts.
- Compare survey proportions with actual customer proportions.
- Identify overrepresented and underrepresented blocks.
- Calculate statistical weights.
- Compare weighted and unweighted survey results.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib

## Methodology
1. Data loading and cleaning.
2. Block-wise frequency calculation.
3. Percentage distribution comparison.
4. Statistical weight calculation.
5. Weighted and unweighted result comparison.
6. Data interpretation.

## Key Findings
- Unweighted result: 48.62%
- Weighted result: 49.36%
- Difference: +0.74 percentage points.
## Results & Visualisation

### Block-wise Survey Comparison
The analysis compares survey response proportions with actual customer proportions across five blocks to identify sampling imbalances.

### Weighted vs. Unweighted Results

| Method | YES Percentage |
|---|---:|
| Unweighted | 48.62% |
| Weighted | 49.36% |

The weighted result increased by 0.74 percentage points after adjusting for differences in block representation.

### Visualisations
Screenshots of the block comparison and weighted versus unweighted results are included in this repository.
## Conclusion
Applying survey weights helps correct the imbalance in respondent representation across blocks. The weighted result provides a more representative estimate of customer preferences based on the actual customer distribution.
## Project Screenshot

### Weighted vs. Unweighted Results
![Weighted Results](weighted_results.png)
