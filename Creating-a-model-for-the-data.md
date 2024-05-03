## Introduction

Up until now, we've employed simple approaches to ensure satisfactory results. However, for a more thorough and quantitative analysis, we're introducing a statistical model for the data.

### Model Goals

1. **Accurate Plate Normalization:** Improve accuracy and foundation of normalization across plates.
2. **Defining Probability Distributions:** Enable defining probability distributions for time-series.

### The Model

In this model, we aim to account for two sources of errors: systematic error due to batch effects and random error affecting each time-point and mutant differently.

The model is represented as follows: $Y(II)^m_{obs} = Y(II)^m_{true} + \delta_b + \epsilon^m$

Where:
- $Y(II)^m_{obs}$: Observed Y(II) time-series of mutant $m$.
- $Y(II)^m_{true}$: 'True' time-series.
- $\delta_b$ : Batch effect.
- $\epsilon^m$ : Random error.

$\delta_b$ models homogenous biological effects, while $\epsilon$ models random experimental errors.

---

### Model checks

One of the assumption we make is about the structure of the batch effect. Indeed, we model it here as an additive effect but this has to be verified. Another possibility for instance would be a scaling batch effect, ie $Y(II)^m_{obs} = \delta_b(Y(II)^m_{true} + \epsilon^m)$.

To check if it is additive of multiplicative, we compute the average range of Y(II) for each plate. Indeed if it was a scaling effect, this range should depend on the plate.

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/e7b2bc5c-67f9-4849-a490-9cdeafb79dca)


