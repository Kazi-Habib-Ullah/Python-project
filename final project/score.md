score: 87.2

Final project score: 87.2/100

## Components and weights

| Component | Score | Weight |
|:--|--:|--:|
| Preliminary report | 90/100 | 15% |
| Final report | 88.3/100 | 35% |
| Presentation and peer review (combined) | 85.6/100 | 50% |

Weighted sum: 87.2

## Final report breakdown

| Aspect | Score |
|:--|--:|
| Sound methodology and correct reasoning | 5/5 |
| Results and their interpretation | 4.5/5 |
| Comparison and discussion of methods | 5/5 |
| Clear writing, figures, and references | 4/5 |
| Code correctness (implements what was proposed) | 4/5 |
| Code documentation and reproducibility | 4/5 |

Final report score: 88.3/100 (sum of the six aspects divided by 30)

### Final report comments

- Excellent methodology: patient-grouped development/test split and CV folds, preprocessing learned within training folds, careful handling of administrative codes and rare levels, SMOTENC applied before one-hot encoding, and a pre-specified selection rule. The report is explicit about what is exploratory (prior EDA, test exposure).
- The twelve model-by-strategy comparison across accuracy, balanced accuracy, macro-F1, early recall/precision, AP, AUC and measured cost is thorough, and the interpretation is balanced: the majority baseline is reported, small differences are not over-claimed, and the cost-vs-benefit question posed at the start is answered.
- The SMOTENC diagnostic (ROS vs. SMOTENC at partial/full balancing) and the generalization-gap and permutation-importance analyses add real insight. Missing: significance tests/CIs for small differences, calibration, and an external test set (all acknowledged).
- Writing is clear but extremely dense (small margins, long paragraphs, many tables); some sections would benefit from plainer summary statements. Only six references and no related-work discussion of readmission modeling beyond Strack et al.
- Code: the notebook runs without errors and reproduces the main twelve-pair study. However, the training-validation gap and permutation-importance results in the report come from a separate 'companion' diagnostic whose source script is not in the repository, so those figures cannot be regenerated.
- README is detailed (environment, checksum, expected outputs, runtime of about 3 h 20 min). Please add the missing companion script and tidy stray files (desktop.ini, duplicate PDFs).

## Preliminary report

Preliminary report score: 90/100

- The benchmark methods seem a little weak and not connected with the literature
- The preprocessing is not clear enough, specifically, what are `median-impute numerical values, encode unknown categories explicitly'? For the course project, I would suggest 
- The description of the XGBoost model is not clear enough. I hope this can be introduced more clearly in your presentation as it is a powerful model
