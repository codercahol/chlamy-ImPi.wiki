# Motivation

Up until now, we have tried to determine if the mutants behaved significantly differently from the WT based on their value difference with the WT's time-series but did not focus on the trends of their signals. 
However, these trends are something interesting from a biological perspective and also because they can help us cluster the time-series together in order to infer clusters of gene that have similar effects. Indeed, if two mutants have the same trend but are shifted from one another, the underlying gene may still have similar functions, and this shift, up to a certain point, may be caused by uncontrolled and unwanted factors.

# Data smoothing

The signal that we have is often too noisy to use it raw for trend detection and quantification, even if we can sometimes see relatively clear trends : 
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/8f0d00ad-be3a-4221-bd7c-69955eb5cb44)

Therefore, before moving forward, we try to find the best smoothing of the time-series data in order to remove some noise and extract meaningful trends.

We rely on classical smoothing techniques and after trying different techniques (polynomial fit, kernel smoothing, Fourier analysis), we settle with local polynomial regression with a gaussian kernel because it allows for some fine-tuning and that well suited for our signal.

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/79b015b7-e278-4af1-ba75-13e9ca67b820)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/0f4f5e35-bd70-46bb-a1dc-725c345c8429)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/483137c7-dd7c-4108-84a7-f4f3cbccae50)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/9553b4e9-a7af-401c-888d-6e17faa846fd)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/9af1ecfc-b5c4-41f7-b1a7-193f1c966b72)

We have two parameters to determine for this smoothing : the degree of the regression and the window of values for the regression, so in the case of a gaussian kernel, the variance $\sigma^2$. 

To get the best parameters, we combine bias-variance tradeoff techniques using cross-validation and an 'expert' view of what window seems right.

When using cross validation on each of the time-series, we find mostly two types of results, the ones where the best parameters are degree 1 and radius between 9 and 13 and the ones where the best parameters are degree 1 and radius superior to 15 which basically means that we do a simple linear regression.

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/81fb7ebe-e48d-4a2b-9c24-19cd251f98df)

In order to keep the information of the shape that can be interesting we choose $\sigma = 10$.

# Quantifying the trends

Based on this smoothing, we can quantify the amount of variation of a given mutant relative to the WT. This feature is interesting because variation of the time-series relative to the WT likely translates into biological mechanisms, so the more variation we have, the more the mechanisms involved should be strong. This is thus an additional information to the starting point or the average value of the Y(II).

To quantify it, we introduce the total variation of the smoothed Y(II). For a function f, we have : $TV(f) = \int_{0}^{T} |f'(t)|dt$.

As the WT should be mostly flat, we expect this TV to be small. And like before, we look at the distribution of the TV of the WT to define outliers in terms of TV, meaning mutants that have a significant variation over time relative to the WT.

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/f49e1d86-eaef-4afe-8954-6982b4d41f8d)

The distribution looks very close to a log normal distribution (according to visual inspection as well as a Kolmogorov-Smirov test), so we use it to determine quantiles.

Using a p-value of 0.05, we can then define this new type of outliers. We find 11937 outliers out of 53523 mutants and light conditions. As expected, we have a false positive rate of outliers among WT of 4.7%.


