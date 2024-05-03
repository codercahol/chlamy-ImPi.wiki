## Introduction

Up until now, we've employed simple approaches to ensure satisfactory results. However, for a more thorough and quantitative analysis, we're introducing a statistical model for the data.

### Model Goals

1. **Accurate Plate Normalization:** Improve accuracy and foundation of normalization across plates.
2. **Defining Probability Distributions:** Enable defining probability distributions for time-series.

### The Model

In this model, we aim to account for two sources of errors: systematic error due to batch effects and random error affecting each time-point and mutant differently.

The model is represented as follows:
$
\[
Y(II)^m_{\text{obs}} = Y(II)^m_{\text{true}} + \delta_b + \epsilon^m
\]

Where:
- \( Y(II)^m_{\text{obs}} \): Observed Y(II) time-series of mutant \( m \).
- \( Y(II)^m_{\text{true}} \): 'True' time-series.
- \( \delta_b \): Batch effect.
- \( \epsilon^m \): Random error.

\( \delta_b \)$ models homogenous biological effects, while $\( \epsilon \)$ models random experimental errors.

---

