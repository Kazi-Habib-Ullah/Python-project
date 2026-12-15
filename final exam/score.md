score: 91.5

Final exam: 91.5/100

| Question | Score |
|:--|--:|
| 1. Simulate the data | 10/10 |
| 2. Split and standardize | 10/10 |
| 3. Principal component regression | 20/20 |
| 4. Gaussian process regression | 20/25 |
| 5. Importance sampling | 18.5/20 |
| 6. Gibbs sampling | 13/15 |

## Breakdown and comments

**Question 1 (Simulate the data): 10/10**  
draws in order 4/4, features X 3/3, response y 3/3  
Comment: Correct.  

**Question 2 (Split and standardize): 10/10**  
permutation and split 4/4, standardize with training stats 4/4, responses and y mean 2/2  
Comment: Correct.  

**Question 3 (Principal component regression): 20/20**  
svd and explained 5/5, scores and validation loop 7/7, k best selection 4/4, test mse 4/4  
Comment: Correct.  

**Question 4 (Gaussian process regression): 20/25**  
rbf kernel 7/7, neg log marginal likelihood 7/7, gp predict 5/7, check value 1/1, short answer 0/3  
Comment: rbf_kernel and NLL correct (check value matched). gp_predict has two typos: `x.shape[0]` (should be `X`) and `.squeez`, so the comparison table errors. No short answer for Part 4.  

**Question 5 (Importance sampling): 18.5/20**  
uniform proposal 7.8/8, shifted exponential proposal 7.8/8, short answer 3/4  
Comment: Correct values; column labels 'Relative Error'/'Nonzer weights' don't match the spec. Short answer: good, though ~74% of uniform draws (not 25%) are wasted.  

**Question 6 (Gibbs sampling): 13/15**  
sampler loop 6/7, summaries 3/4, short answer 4/4  
Comment: Typo `sqrt(1 - rho*2)` gives the wrong conditional SD (sds ~2.15). corr/lag1 return full matrices, and the key is misspelled 'log1'. Short answer: excellent.
