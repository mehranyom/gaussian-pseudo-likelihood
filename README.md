# When can you trust the standard errors?

A simulation study of what happens when you fit a linear regression by Gaussian maximum likelihood but the errors aren't actually Gaussian.

The short answer: the regression coefficients are fine, but the usual confidence interval for the error variance is wrong, and collecting more data doesn't fix it. A different standard error (the "sandwich" estimator) does.

**[Read the full report](https://mehranyom.github.io/gaussian-pseudo-likelihood/report.html)**, with the derivations, code and plots.

## What we did

We simulated 5,000 datasets from a simple linear regression, once with Normal errors and once with skewed errors (a centred Gamma with the same mean and variance). On each dataset we computed the same Gaussian estimator and compared the results with what the theory predicts. Then we repeated everything for sample sizes from 25 to 1,000, to see which problems disappear with more data and which don't.

## What we found

Share of 95% confidence intervals for the error variance that contain the true value, with skewed errors:

| Sample size | Usual interval | Sandwich interval |
| ---: | ---: | ---: |
| 25 | 72.0% | 72.4% |
| 100 | 76.8% | 85.7% |
| 250 | 78.0% | 90.5% |
| 1,000 | 79.4% | 93.8% |

- The usual interval gets stuck. In theory its coverage tends to 78.5%, however large the sample is, because its variance formula assumes a kurtosis that skewed errors don't have.
- The sandwich interval moves towards 95%, but slowly. In small samples it still misses too often.
- The intervals for the coefficients stay close to 95% with both kinds of errors (93.9% and 94.5% with skewed errors, at n = 100).

The right-hand plot shows the same coverage numbers, with Normal errors in blue for comparison ("naive" is the usual interval). The left-hand plot shows which effects fade as the sample grows and which one stays.

![Left: skewness and spread of the estimators by sample size. Right: coverage of the intervals by sample size.](figures/coverage.png)

## Run it yourself

You need R with the `rmarkdown` package. The random seed is fixed in the code.

```r
rmarkdown::render("report.Rmd")
```

## Authors

Ali Adham and Hamidreza Mardani. We wrote this for the Statistical Theory course at the University of Milan, 2026/27.
