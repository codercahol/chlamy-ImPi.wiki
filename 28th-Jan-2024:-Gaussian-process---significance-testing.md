# Motivation

We've started looking at different outlier detection methods. So far we've considered manual feature extraction + GMM, as well as separating time series using a distance metric between time series. I wanted a more statistically sophisticated method, which would allow us to choose a significance threshold and test the null hypothesis that a mutant exhibits the same time series as the wild type. In this post I briefly describe such a method.


## Gaussian Processes

A GP is a distribution over functions, such that the function values at any finite set of points is multivariate Gaussian. This property is key, since if we fit a GP to our observed WT time series, we obtain a multivariate Gaussian which describes the mean behavior and covariance between all these time points. This GP can learn the variation between WT replicates, which is important in deciding whether a mutant is behaving significantly differently or not.

## Significance testing

The Mahalanobis distance between a distribution with mean $\mu$ and covariance $\Sigma$ is given by:

$$
D_M(\mathbf{x}) = \sqrt{(\mathbf{x} - \boldsymbol{\mu})^\top \Sigma^{-1} (\mathbf{x} - \boldsymbol{\mu})}
$$

For a multivariate Gaussian, the squared Mahalanobis distance for points sampled from that same distribution follows a chi-squared distribution (with degrees of freedom equal to the dimensionality). Therefore, given a multivariate Gaussian obtained from fitting a Gaussian Process to our wild-type time series data, for a new time series obtained from some mutant, we can test the null hypothesis that _the mutant time series is drawn from the same distribution as the WT_. It is straightforward to choose a p-value, and then decide whether this mutant is significantly different or not!

# Results

This shows the fitted Gaussian Process to 10 randomly sampled WT runs. My laptop isn't powerful enough to fit a dense GP to all ~400 WT runs since this involves inverting a 16,000 x 16,000 covariance matrix. This should be fine on a machine with more memory, or we can use sparse/low rank GP methods. We are just considering the 20H HL treatment.

![gp_fig_2](https://github.com/codercahol/chlamy-ImPi/assets/11088372/ec9bdfe6-bcc8-457a-b351-d6903f82f0eb)

Again, just showing the parameters found after fitting a RBF + Diagonal kernel to the WT data. There is certainly scope for more sophisticated kernels but I think this captures the variation. Note that I cut off the first and last Fv/Fm values, because this simple GP is only appropriate for smooth functions.

![gp_fig_3](https://github.com/codercahol/chlamy-ImPi/assets/11088372/ae4283db-6c36-44b7-9d1d-be5792969986)

Finally, for each of the ~3000 mutants, we can compute a likelihood, a Mahalanobis distance, and a significance test that it is different to WT. In the following plot, I have shown the 100 most likely (red) and 100 least likely (blue) mutants, overlaid on the WT time series. The results seem very plausible. 

![gp_fig_4](https://github.com/codercahol/chlamy-ImPi/assets/11088372/f570b15e-9b3b-4ec7-9e0a-1fac9cea3343)

Using a p-value of 5%, we get the following results from our hypothesis testing:

```
Number of mutants which are likely to be WT: 511
Number of mutants which are significantly different to WT: 2274
```

Is this expected, biologically speaking?


# Limitations

This is just a very brief sketch of how this approach could be used. Of all the approaches so far, I think this is worth pursuing and building into a publication quality approach for outlier detection. However at present there are two glaring issues which need to be addressed. First, we are currently not grouping results by gene, and filtering out genes which are inconsistent between replicates. This method would need to be extended somehow to also do this (I have commented in the code one possible approach). Second, we are finding outliers by running thousands of significance tests and so must be very careful to think about what is valid statistically to ensure we aren't accidentally p-hacking. One of the advantages of this approach however, is that we can control our expected false positive and false negative rates. 

# Appendix 1:

I think that the suprisingly high null hypothesis rejection rate is because individual sequences are quite noisy, and learning the covariance matrix from a large number of WT wells tends to smooth out this variation? Perhaps we should apply a rolling average to the input data. This changes the entire output from:

![gp_fig_5](https://github.com/codercahol/chlamy-ImPi/assets/11088372/220c62b0-3b91-4402-804f-a6365a3dc819)

To (9-point rolling average):

![gp_fig_6](https://github.com/codercahol/chlamy-ImPi/assets/11088372/3b57d6f0-56d6-42cc-bdbc-7b752006f1d8)

And increases the number of successful null hypotheses from 500 to 700.


