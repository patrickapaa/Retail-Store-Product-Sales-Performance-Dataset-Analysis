# Retail-Store-Product-Sales-Dataset-Analysis



<img width="792" height="397" alt="Retail Store Logo" src="https://github.com/user-attachments/assets/6c01fe00-159e-4c33-af94-72a3bc07bd15" />



 Exploratory data analysis of retail store product sales to uncover top performing drivers of store footfall
# Retail Footfall, Pricing & Customer Experience Analysis

An exploratory retail analytics portfolio project examining how pricing, promotions, advertising, competitor price gaps, stock, weather and customer sentiment are associated with store footfall. The analysis uses 15,000 observations and combines correlation matrices with six multiple linear regression models.

> **Headline:** Advertising spend has the strongest reported linear association with footfall (r = 0.789; one-predictor R² = 62.3%). Promotion intensity adds a positive adjusted association in its model. Price and discount effects depend on which variables are considered together. Weather, stock, competitor price gaps and customer sentiment have statistically detectable associations in some models, but little explanatory power for footfall overall.

## Business Questions examined

1. How are selling prices and discount percentages associated with footfall?
2. How do promotion intensity and discount percentage relate to footfall?
3. What is the relationship between advertising spend and footfall?
4. How do store prices compare with competitor prices, and are price gaps associated with footfall?
5. How are weather index and stock level associated with footfall?
6. How do customer sentiment and return rates relate to each other and to footfall?

## Results at a glance

| Footfall model | Predictors | R² | Adjusted R² | F statistic | N |
|---|---|---:|---:|---:|---:|
| Price + discount | Price, Discount % | 0.193 | 0.193 | 1,792.43 | 15,000 |
| Promotion + discount | Promotion intensity, Discount % | 0.288 | 0.288 | 3,038.65 | 15,000 |
| Advertising | Ad spend | **0.623** | **0.623** | 24,781.93 | 15,000 |
| Competitor-store price gap | Competitor price less store price | 0.024 | 0.024 | 370.44 | 15,000 |
| Weather + stock | Weather index, Stock level | 0.022 | 0.022 | 166.41 | 15,000 |
| Sentiment + returns | Customer sentiment, Return rate % | 0.048 | 0.047 | 374.51 | 15,000 |

All models are reported as statistically significant at p < 0.001 (the supplied output rounds some significance values to 0). Statistical significance does not imply strong predictive value: several models explain only a small share of footfall variation.

![R-squared comparison across reported footfall models](outputs/charts/model-r2.svg)

*Figure 1. R² values transcribed from the supplied regression summaries. These compare in-sample fit; they do not establish causality or guarantee out-of-sample performance.*

## Regression results

Coefficients are unstandardized and interpreted as the average change in the modelled footfall outcome for a one-unit increase in a predictor, holding other included predictors constant. The meaning of a “unit” depends on the source variable's scale.

| Model | Predictor | Coefficient | 95% confidence interval | p-value (reported) |
|---|---|---:|---:|---:|
| Price + discount | Price | -0.554 | [-0.616, -0.493] | < 0.001 |
|  | Discount % | +4.541 | [4.348, 4.735] | < 0.001 |
| Promotion + discount | Promotion intensity | +22.884 | [21.961, 23.806] | < 0.001 |
|  | Discount % | -2.545 | [-2.900, -2.190] | < 0.001 |
| Advertising | Ad spend | +0.406 | [0.401, 0.411] | < 0.001 |
| Competitor-store gap | Competitor price − store price | -2.358 | [-2.598, -2.118] | < 0.001 |
| Weather + stock | Weather index | +2.126 | [1.765, 2.487] | < 0.001 |
|  | Stock level | +0.191 | [0.165, 0.217] | < 0.001 |
| Sentiment + returns | Customer sentiment | +101.470 | [93.984, 108.957] | < 0.001 |
|  | Return rate % | +641.804 | [586.508, 697.101] | < 0.001 |

The reported coefficients are model-specific, not directly comparable in size across predictors with different units or scales. In particular, the positive adjusted return-rate coefficient in the footfall model should not be read as evidence that returns cause more visits.

## Correlation findings

| Variables | Pearson r | Summary |
|---|---:|---|
| Advertising spend – footfall | **+0.789** | Strong positive association; strongest reported association with footfall |
| Promotion intensity – footfall | +0.528 | Moderate positive association |
| Discount % – footfall | +0.420 | Moderate positive association in the pairwise matrix |
| Price – footfall | -0.281 | Weak-to-moderate negative association |
| Competitor price – store price | +0.969 | Prices move very closely together in this sample |
| Competitor-minus-store gap – footfall | -0.155 | Weak negative association |
| Weather index – footfall | +0.091 | Negligible positive association |
| Stock level – footfall | +0.114 | Very weak positive association |
| Customer sentiment – return rate | **-0.673** | Strong negative association |
| Customer sentiment – footfall | +0.121 | Very weak positive association |
| Return rate – footfall | +0.052 | Negligible association |
| Promotion intensity – discount % | **+0.881** | Very strong association; potential collinearity in joint models |

![Selected reported correlations](outputs/charts/key-correlations.svg)

*Figure 2. Selected Pearson correlations transcribed from the supplied matrices. Positive and negative values indicate direction; the plot is descriptive, not causal.*

## Interpretation for decision-makers

### Advertising and promotion

Advertising spend is the clearest footfall correlate and its simple regression explains 62.3% of in-sample variation. This makes it a strong candidate for budget effectiveness analysis, but the reported summary alone cannot establish incremental return on ad spend. The supplied narrative describes traffic flattening at higher spend; without the source chart or raw data, that visual pattern cannot be independently verified. Test for diminishing returns using a nonlinear or segmented model and validate on a time-based holdout before reallocating budgets.

Promotion intensity has a positive adjusted coefficient (+22.884) alongside discounts, while the discount coefficient becomes negative (-2.545). Yet their pairwise correlation is very high (r = 0.881), indicating substantial overlap. This sign change can arise from collinearity or suppression and does not show that discounts reduce traffic in general. Compare campaign groups or use a design that separates promotion exposure from discount depth.

### Pricing and competitor context

In the price-plus-discount model, higher price is associated with lower footfall and greater discount with higher footfall, conditional on the other predictor. Store and competitor prices are highly correlated (r = 0.969); the competitor-minus-store gap has only a weak association with footfall and its model has R² = 0.024. This suggests the observed gap alone has limited predictive value for traffic. Evaluate margin, conversion and product-level elasticity before drawing pricing decisions.

### Stock, weather, sentiment and returns

Weather and stock have positive coefficients, but their joint model explains only 2.2% of footfall variation. They may be useful operational context, rather than strong standalone traffic forecasts. Sentiment and return rate together explain 4.8% of footfall variation. Separately, the pairwise correlation between sentiment and return rate is strongly negative (r = -0.673). This is consistent with better sentiment accompanying lower returns in the sample, but the data do not establish direction or causality.

## Recommended next steps

- Recover the raw dataset with dates, store and product identifiers, units, and variable definitions.
- Reconcile the BQ6 question with its model: the supplied footfall regression predicts footfall from sentiment and returns; it does not estimate return rate from sentiment. Fit a separate return-rate model if that is the business question.
- Check predictor distributions, outliers, missingness, scaling and model assumptions; quantify multicollinearity, especially for promotion intensity and discounts.
- Add time, store and product controls, and test nonlinear effects and interactions where commercially justified.
- Evaluate predictive performance on a holdout set; use experiments or credible quasi-experimental designs to estimate causal campaign impact.
- Connect footfall to conversion, units sold, revenue, margin and returns so recommendations optimize profitable outcomes, not traffic alone.

## Data and method notes

The supplied interpretation reports that the original data had 15,000 observations, no duplicate rows, and an unlabelled sequential first column that was removed. A second sentiment column was recoded into Positive/Negative categories for further exploration. The supplied files do not include the raw data, full variable dictionary, chart files, or reproducible code, so this README reports the supplied model outputs without independently recalculating them. The source notes missing product identifiers, transaction dates, sales volume and revenue fields.

Correlation measures pairwise linear association. Regression coefficients are conditional on the predictors included in each specific model. Neither method alone supports causal conclusions. Very small p-values are expected with a sample of this size and should be considered alongside effect size, uncertainty, model fit and business value. In the regression output, “Significance F = 0” is a display-rounding artifact; it means the p-value is below the software's display precision, not literally zero.

## Repository contents

- `README.md` — project overview, results, interpretation and recommendations.
- `outputs/charts/model-r2.svg` — comparison of reported regression R² values.
- `outputs/charts/key-correlations.svg` — selected correlations from the supplied matrices.

## Tools and techniques

Exploratory data analysis · Pearson correlation · Multiple linear regression · Confidence intervals · Retail pricing and promotion analytics · Customer experience analysis
# Retail Footfall, Pricing & Customer Experience Analysis

An exploratory retail analytics portfolio project examining how pricing, promotions, advertising, competitor price gaps, stock, weather and customer sentiment are associated with store footfall. The analysis uses 15,000 observations and combines correlation matrices with six multiple linear regression models.

> **Headline:** Advertising spend has the strongest reported linear association with footfall (r = 0.789; one-predictor R² = 62.3%). Promotion intensity adds a positive adjusted association in its model. Price and discount effects depend on which variables are considered together. Weather, stock, competitor price gaps and customer sentiment have statistically detectable associations in some models, but little explanatory power for footfall overall.

## Questions examined

1. How are selling prices and discount percentages associated with footfall?
2. How do promotion intensity and discount percentage relate to footfall?
3. What is the relationship between advertising spend and footfall?
4. How do store prices compare with competitor prices, and are price gaps associated with footfall?
5. How are weather index and stock level associated with footfall?
6. How do customer sentiment and return rates relate to each other and to footfall?

## Results at a glance

| Footfall model | Predictors | R² | Adjusted R² | F statistic | N |
|---|---|---:|---:|---:|---:|
| Price + discount | Price, Discount % | 0.193 | 0.193 | 1,792.43 | 15,000 |
| Promotion + discount | Promotion intensity, Discount % | 0.288 | 0.288 | 3,038.65 | 15,000 |
| Advertising | Ad spend | **0.623** | **0.623** | 24,781.93 | 15,000 |
| Competitor-store price gap | Competitor price less store price | 0.024 | 0.024 | 370.44 | 15,000 |
| Weather + stock | Weather index, Stock level | 0.022 | 0.022 | 166.41 | 15,000 |
| Sentiment + returns | Customer sentiment, Return rate % | 0.048 | 0.047 | 374.51 | 15,000 |

All models are reported as statistically significant at p < 0.001 (the supplied output rounds some significance values to 0). Statistical significance does not imply strong predictive value: several models explain only a small share of footfall variation.

![R-squared comparison across reported footfall models](outputs/charts/model-r2.svg)

*Figure 1. R² values transcribed from the supplied regression summaries. These compare in-sample fit; they do not establish causality or guarantee out-of-sample performance.*

## Regression results

Coefficients are unstandardized and interpreted as the average change in the modelled footfall outcome for a one-unit increase in a predictor, holding other included predictors constant. The meaning of a “unit” depends on the source variable's scale.

| Model | Predictor | Coefficient | 95% confidence interval | p-value (reported) |
|---|---|---:|---:|---:|
| Price + discount | Price | -0.554 | [-0.616, -0.493] | < 0.001 |
|  | Discount % | +4.541 | [4.348, 4.735] | < 0.001 |
| Promotion + discount | Promotion intensity | +22.884 | [21.961, 23.806] | < 0.001 |
|  | Discount % | -2.545 | [-2.900, -2.190] | < 0.001 |
| Advertising | Ad spend | +0.406 | [0.401, 0.411] | < 0.001 |
| Competitor-store gap | Competitor price − store price | -2.358 | [-2.598, -2.118] | < 0.001 |
| Weather + stock | Weather index | +2.126 | [1.765, 2.487] | < 0.001 |
|  | Stock level | +0.191 | [0.165, 0.217] | < 0.001 |
| Sentiment + returns | Customer sentiment | +101.470 | [93.984, 108.957] | < 0.001 |
|  | Return rate % | +641.804 | [586.508, 697.101] | < 0.001 |

The reported coefficients are model-specific, not directly comparable in size across predictors with different units or scales. In particular, the positive adjusted return-rate coefficient in the footfall model should not be read as evidence that returns cause more visits.

## Correlation findings

| Variables | Pearson r | Summary |
|---|---:|---|
| Advertising spend – footfall | **+0.789** | Strong positive association; strongest reported association with footfall |
| Promotion intensity – footfall | +0.528 | Moderate positive association |
| Discount % – footfall | +0.420 | Moderate positive association in the pairwise matrix |
| Price – footfall | -0.281 | Weak-to-moderate negative association |
| Competitor price – store price | +0.969 | Prices move very closely together in this sample |
| Competitor-minus-store gap – footfall | -0.155 | Weak negative association |
| Weather index – footfall | +0.091 | Negligible positive association |
| Stock level – footfall | +0.114 | Very weak positive association |
| Customer sentiment – return rate | **-0.673** | Strong negative association |
| Customer sentiment – footfall | +0.121 | Very weak positive association |
| Return rate – footfall | +0.052 | Negligible association |
| Promotion intensity – discount % | **+0.881** | Very strong association; potential collinearity in joint models |

![Selected reported correlations](outputs/charts/key-correlations.svg)

*Figure 2. Selected Pearson correlations transcribed from the supplied matrices. Positive and negative values indicate direction; the plot is descriptive, not causal.*

## Interpretation for decision-makers

### Advertising and promotion

Advertising spend is the clearest footfall correlate and its simple regression explains 62.3% of in-sample variation. This makes it a strong candidate for budget effectiveness analysis, but the reported summary alone cannot establish incremental return on ad spend. The supplied narrative describes traffic flattening at higher spend; without the source chart or raw data, that visual pattern cannot be independently verified. Test for diminishing returns using a nonlinear or segmented model and validate on a time-based holdout before reallocating budgets.

Promotion intensity has a positive adjusted coefficient (+22.884) alongside discounts, while the discount coefficient becomes negative (-2.545). Yet their pairwise correlation is very high (r = 0.881), indicating substantial overlap. This sign change can arise from collinearity or suppression and does not show that discounts reduce traffic in general. Compare campaign groups or use a design that separates promotion exposure from discount depth.

### Pricing and competitor context

In the price-plus-discount model, higher price is associated with lower footfall and greater discount with higher footfall, conditional on the other predictor. Store and competitor prices are highly correlated (r = 0.969); the competitor-minus-store gap has only a weak association with footfall and its model has R² = 0.024. This suggests the observed gap alone has limited predictive value for traffic. Evaluate margin, conversion and product-level elasticity before drawing pricing decisions.

### Stock, weather, sentiment and returns

Weather and stock have positive coefficients, but their joint model explains only 2.2% of footfall variation. They may be useful operational context, rather than strong standalone traffic forecasts. Sentiment and return rate together explain 4.8% of footfall variation. Separately, the pairwise correlation between sentiment and return rate is strongly negative (r = -0.673). This is consistent with better sentiment accompanying lower returns in the sample, but the data do not establish direction or causality.

## Recommended next steps in the analysis

- To recover the raw dataset with dates, store and product identifiers, units, and variable definitions.
- To further reconcile the BQ6 question with its model: the supplied footfall regression predicts footfall from sentiment and returns; it does not estimate return rate from sentiment. Fit a separate return-rate model if that is the business question.
- Check predictor distributions, outliers, missingness, scaling and model assumptions; quantify multicollinearity, especially for promotion intensity and discounts.
- Add time, store and product controls, and test nonlinear effects and interactions where commercially justified.
- Evaluate predictive performance on a holdout set; use experiments or credible quasi-experimental designs to estimate causal campaign impact.
- Connect footfall to conversion, units sold, revenue, margin and returns so recommendations optimize profitable outcomes, not traffic alone.

## Data and method notes

The supplied interpretation reports that the original data had 15,000 observations, no duplicate rows, and an unlabelled sequential first column that was removed. A second sentiment column was recoded into Positive/Negative categories for further exploration. The supplied files do not include the raw data, full variable dictionary, chart files, or reproducible code, so this README reports the supplied model outputs without independently recalculating them. The source notes missing product identifiers, transaction dates, sales volume and revenue fields.

Correlation measures pairwise linear association. Regression coefficients are conditional on the predictors included in each specific model. Neither method alone supports causal conclusions. Very small p-values are expected with a sample of this size and should be considered alongside effect size, uncertainty, model fit and business value. In the regression output, “Significance F = 0” is a display-rounding artifact; it means the p-value is below the software's display precision, not literally zero.

## Repository contents

- `README.md` — project overview, results, interpretation and recommendations.
- `outputs/charts/model-r2.svg` — comparison of reported regression R² values.
- `outputs/charts/key-correlations.svg` — selected correlations from the supplied matrices.

## Tools and techniques

Exploratory data analysis · Pearson correlation · Multiple linear regression · Confidence intervals · Retail pricing and promotion analytics · Customer experience analysis
# Retail Footfall, Pricing & Customer Experience Analysis

An exploratory retail analytics portfolio project examining how pricing, promotions, advertising, competitor price gaps, stock, weather and customer sentiment are associated with store footfall. The analysis uses 15,000 observations and combines correlation matrices with six multiple linear regression models.

> **Headline:** Advertising spend has the strongest reported linear association with footfall (r = 0.789; one-predictor R² = 62.3%). Promotion intensity adds a positive adjusted association in its model. Price and discount effects depend on which variables are considered together. Weather, stock, competitor price gaps and customer sentiment have statistically detectable associations in some models, but little explanatory power for footfall overall.

## Questions examined

1. How are selling prices and discount percentages associated with footfall?
2. How do promotion intensity and discount percentage relate to footfall?
3. What is the relationship between advertising spend and footfall?
4. How do store prices compare with competitor prices, and are price gaps associated with footfall?
5. How are weather index and stock level associated with footfall?
6. How do customer sentiment and return rates relate to each other and to footfall?

## Results at a glance

| Footfall model | Predictors | R² | Adjusted R² | F statistic | N |
|---|---|---:|---:|---:|---:|
| Price + discount | Price, Discount % | 0.193 | 0.193 | 1,792.43 | 15,000 |
| Promotion + discount | Promotion intensity, Discount % | 0.288 | 0.288 | 3,038.65 | 15,000 |
| Advertising | Ad spend | **0.623** | **0.623** | 24,781.93 | 15,000 |
| Competitor-store price gap | Competitor price less store price | 0.024 | 0.024 | 370.44 | 15,000 |
| Weather + stock | Weather index, Stock level | 0.022 | 0.022 | 166.41 | 15,000 |
| Sentiment + returns | Customer sentiment, Return rate % | 0.048 | 0.047 | 374.51 | 15,000 |

All models are reported as statistically significant at p < 0.001 (the supplied output rounds some significance values to 0). Statistical significance does not imply strong predictive value: several models explain only a small share of footfall variation.

![R-squared comparison across reported footfall models](outputs/charts/model-r2.svg)

*Figure 1. R² values transcribed from the supplied regression summaries. These compare in-sample fit; they do not establish causality or guarantee out-of-sample performance.*

## Regression results

Coefficients are unstandardized and interpreted as the average change in the modelled footfall outcome for a one-unit increase in a predictor, holding other included predictors constant. The meaning of a “unit” depends on the source variable's scale.

| Model | Predictor | Coefficient | 95% confidence interval | p-value (reported) |
|---|---|---:|---:|---:|
| Price + discount | Price | -0.554 | [-0.616, -0.493] | < 0.001 |
|  | Discount % | +4.541 | [4.348, 4.735] | < 0.001 |
| Promotion + discount | Promotion intensity | +22.884 | [21.961, 23.806] | < 0.001 |
|  | Discount % | -2.545 | [-2.900, -2.190] | < 0.001 |
| Advertising | Ad spend | +0.406 | [0.401, 0.411] | < 0.001 |
| Competitor-store gap | Competitor price − store price | -2.358 | [-2.598, -2.118] | < 0.001 |
| Weather + stock | Weather index | +2.126 | [1.765, 2.487] | < 0.001 |
|  | Stock level | +0.191 | [0.165, 0.217] | < 0.001 |
| Sentiment + returns | Customer sentiment | +101.470 | [93.984, 108.957] | < 0.001 |
|  | Return rate % | +641.804 | [586.508, 697.101] | < 0.001 |

The reported coefficients are model-specific, not directly comparable in size across predictors with different units or scales. In particular, the positive adjusted return-rate coefficient in the footfall model should not be read as evidence that returns cause more visits.

## Correlation findings

| Variables | Pearson r | Summary |
|---|---:|---|
| Advertising spend – footfall | **+0.789** | Strong positive association; strongest reported association with footfall |
| Promotion intensity – footfall | +0.528 | Moderate positive association |
| Discount % – footfall | +0.420 | Moderate positive association in the pairwise matrix |
| Price – footfall | -0.281 | Weak-to-moderate negative association |
| Competitor price – store price | +0.969 | Prices move very closely together in this sample |
| Competitor-minus-store gap – footfall | -0.155 | Weak negative association |
| Weather index – footfall | +0.091 | Negligible positive association |
| Stock level – footfall | +0.114 | Very weak positive association |
| Customer sentiment – return rate | **-0.673** | Strong negative association |
| Customer sentiment – footfall | +0.121 | Very weak positive association |
| Return rate – footfall | +0.052 | Negligible association |
| Promotion intensity – discount % | **+0.881** | Very strong association; potential collinearity in joint models |

![Selected reported correlations](outputs/charts/key-correlations.svg)

*Figure 2. Selected Pearson correlations transcribed from the supplied matrices. Positive and negative values indicate direction; the plot is descriptive, not causal.*

## Interpretation for decision-makers

### Advertising and promotion

Advertising spend is the clearest footfall correlate and its simple regression explains 62.3% of in-sample variation. This makes it a strong candidate for budget effectiveness analysis, but the reported summary alone cannot establish incremental return on ad spend. The supplied narrative describes traffic flattening at higher spend; without the source chart or raw data, that visual pattern cannot be independently verified. Test for diminishing returns using a nonlinear or segmented model and validate on a time-based holdout before reallocating budgets.

Promotion intensity has a positive adjusted coefficient (+22.884) alongside discounts, while the discount coefficient becomes negative (-2.545). Yet their pairwise correlation is very high (r = 0.881), indicating substantial overlap. This sign change can arise from collinearity or suppression and does not show that discounts reduce traffic in general. Compare campaign groups or use a design that separates promotion exposure from discount depth.

### Pricing and competitor context

In the price-plus-discount model, higher price is associated with lower footfall and greater discount with higher footfall, conditional on the other predictor. Store and competitor prices are highly correlated (r = 0.969); the competitor-minus-store gap has only a weak association with footfall and its model has R² = 0.024. This suggests the observed gap alone has limited predictive value for traffic. Evaluate margin, conversion and product-level elasticity before drawing pricing decisions.

### Stock, weather, sentiment and returns

Weather and stock have positive coefficients, but their joint model explains only 2.2% of footfall variation. They may be useful operational context, rather than strong standalone traffic forecasts. Sentiment and return rate together explain 4.8% of footfall variation. Separately, the pairwise correlation between sentiment and return rate is strongly negative (r = -0.673). This is consistent with better sentiment accompanying lower returns in the sample, but the data do not establish direction or causality.

## Recommended next steps in the analysis

- Recover the raw dataset with dates, store and product identifiers, units, and variable definitions.
- Reconcile the BQ6 question with its model: the supplied footfall regression predicts footfall from sentiment and returns; it does not estimate return rate from sentiment. Fit a separate return-rate model if that is the business question.
- Check predictor distributions, outliers, missingness, scaling and model assumptions; quantify multicollinearity, especially for promotion intensity and discounts.
- Add time, store and product controls, and test nonlinear effects and interactions where commercially justified.
- Evaluate predictive performance on a holdout set; use experiments or credible quasi-experimental designs to estimate causal campaign impact.
- Connect footfall to conversion, units sold, revenue, margin and returns so recommendations optimize profitable outcomes, not traffic alone.

## Data and method notes

The supplied interpretation reports that the original data had 15,000 observations, no duplicate rows, and an unlabelled sequential first column that was removed. A second sentiment column was recoded into Positive/Negative categories for further exploration. The supplied files do not include the raw data, full variable dictionary, chart files, or reproducible code, so this README reports the supplied model outputs without independently recalculating them. The source notes missing product identifiers, transaction dates, sales volume and revenue fields.

Correlation measures pairwise linear association. Regression coefficients are conditional on the predictors included in each specific model. Neither method alone supports causal conclusions. Very small p-values are expected with a sample of this size and should be considered alongside effect size, uncertainty, model fit and business value. In the regression output, “Significance F = 0” is a display-rounding artifact; it means the p-value is below the software's display precision, not literally zero.

## Repository contents

- `README.md` — project overview, results, interpretation and recommendations.
- `outputs/charts/model-r2.svg` — comparison of reported regression R² values.
- `outputs/charts/key-correlations.svg` — selected correlations from the supplied matrices.

## Tools and techniques

Exploratory data analysis · Pearson correlation · Multiple linear regression · Confidence intervals · Retail pricing and promotion analytics · Customer experience analysis 

## Author

**Patrick Apaa**  
Retail analytics | Data analysis | Business decision support



