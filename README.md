# SA2: Probability and Statistics Analysis of the Diamonds Dataset

A complete R Markdown probability and statistics report using the built-in `ggplot2::diamonds` dataset (`n = 53,940`). The report explores random variables, distributions, transformations, moments, joint and conditional distributions, independence, sums, and limit theorems.

- **Author:** Joshua L. Hermosada
- **Primary source:** [`SA2.rmd`](SA2.rmd)
- **Generated report:** [`SA2.pdf`](SA2.pdf)

## Project Overview

The analysis examines retail diamond prices and related measurements using both empirical and theoretical probability methods.

### Topics Covered

1. **Dataset exploration and preparation**
   - Data quality checks
   - Missing values and duplicate records
   - Measurement scales
   - Descriptive statistics and visualizations

2. **Functions of random variables**
   - Empirical CDF
   - Log transformation: $Y = \ln(1 + X)$
   - CDF and density relationships
   - LOTUS, raw moments, variances, and empirical MGF

3. **Joint and marginal distributions**
   - Tertile discretization of carat and price
   - Empirical joint PMF
   - Marginal PMFs
   - Probability axioms and joint event calculations

4. **Conditional distributions and independence**
   - Conditional PMFs of price tier given carat tier
   - Conditional price moments given cut quality
   - Independence comparison and Pearson chi-square test
   - Paired versus independently resampled sums

5. **Limit theorems**
   - Markov's inequality
   - Chebyshev's inequality
   - Weak Law of Large Numbers (WLLN)
   - Central Limit Theorem (CLT)

## Key Findings

- The `diamonds` dataset contains **53,940 observations** and **10 variables** with no missing values.
- Diamond **price** and **carat** are strongly right-skewed.
- `Ideal`, `Premium`, and `Very Good` cuts account for nearly 88% of the observations.
- The log transformation $Y = \ln(1 + X)$ substantially reduces price variance and tail magnitude.
- Carat tier and price tier show strong positive dependence.
- Pearson's chi-square test strongly rejects independence between carat tier and price tier.
- Length and width have a positive empirical covariance, so their paired sum has greater variance than an independently resampled sum.
- Markov's and Chebyshev's inequalities provide valid but conservative probability bounds.
- Bootstrap simulations show that sample means concentrate around the true empirical mean as sample size grows, illustrating the WLLN.

## Main Variables

| Variable | Meaning | Type |
|---|---|---|
| `price` | Retail price in US dollars | Continuous, ratio |
| `carat` | Diamond weight in carats | Continuous, ratio |
| `table` | Width of the diamond's top facet | Continuous, ratio |
| `cut` | Fair, Good, Very Good, Premium, or Ideal | Ordinal categorical |
| `x` | Diamond length in millimeters | Continuous |
| `y` | Diamond width in millimeters | Continuous |

## Visualizations

The report includes:

- Histograms and density plots
- Bar charts and boxplots
- Empirical CDF and MGF plots
- A joint-PMF heatmap
- Conditional density and histogram plots
- Paired versus independent sum distributions
- WLLN convergence boxplots
- CLT standardized-sample-mean histograms

A custom pink/berry theme is applied consistently throughout the R graphics and PDF section headings.

## Rebuilding the PDF

### Requirements

- R
- R Markdown
- `rmarkdown`
- `knitr`
- `ggplot2`
- `dplyr`
- A working LaTeX installation, such as TinyTeX

The required R packages can be installed with:

```r
install.packages(c("rmarkdown", "knitr", "ggplot2", "dplyr"))
```

TinyTeX can be installed from R with:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

### Render

From the project directory:

```r
Rscript -e 'rmarkdown::render("SA2.rmd", output_format = "pdf_document")'
```

This produces `SA2.pdf`.

## Reproducibility

The random simulations use fixed seeds where applicable. In particular:

- Part IV independent sums use `set.seed(2026)`.
- Part V WLLN simulations use `set.seed(2026)`.

The report uses the diamonds data bundled with `ggplot2`, so no external dataset download is required.

## Repository Files

- `SA2.rmd` — complete R Markdown source
- `SA2.pdf` — generated PDF report
- `README.md` — project summary