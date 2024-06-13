### Introduction

Now that we have adopted the following model : $Y(II)^m_{obs} = Y(II)^m_{true} + \delta_b + \epsilon^m$

with $\epsilon$ a gaussian vector, we have to understand a bit better the structure of epsilon to determine which mutants behave significantly different from the WT and which differences can be attributed to the error modeled by $\epsilon$.

### Estimating $\epsilon$

We can visualize $\epsilon$ by plotting $Y(II)^WT_{norm}$ : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/97fc04b0-18d0-4530-b531-30f5ad2de982)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/3aa4248f-4cda-495f-a61b-f436a84f5530)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/32466563-9280-42cc-8820-4f720331bf10)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/6c2bf008-9519-4e52-ac4b-b474b5d79bc0)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/85a0af88-db7a-420d-a544-8da83d075c04)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/05723abd-7b2d-4005-8d42-af2d804a28fa)


This plot shows that $\epsilon$ cannot be perfectly modeled (as it is often done) by simple independent gaussian errors with same variance, ie with a covariance matrix $\Sigma = \sigma^2 I_n$, where $n$ is the number of time-points.

Indeed, the trajectories show patterns, meaning that although $\epsilon$ is centered around 0, the errors are correlated with each other, ie if a WT starts higher than the average trajectory, it is likely to stay higher.

We can visualize the covariance matrix by estimating it with the empirical estimator, which yields the following matrices : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/6139e8b7-e8d1-473a-bfff-abac8303ee17)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/8eacaf7c-80cc-4bc3-9088-483e746f252d)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/39a9c85e-b15b-4258-ad18-29ed79b7d9cc)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/bda18935-14c5-4208-a1c6-fab7bf762646)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/dd5ed0b1-db1d-4b06-9b49-9f17cc66c9ee)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/edc5d2fe-a48a-4b1f-808a-033a90ef4e6d)


If we model $\epsilon$ with a diagonal covariance matrix, meaning that we neglect the interaction between different time-points, and try tu reduce the data, we get the following figures : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/935fd7cc-d0b4-4053-ac70-edf0f342813f)

This figure still looks pretty different from a standard n-dimensional gaussian vector.

However, when we take into account the whole estimated covariance matrix, we get : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/3162f534-9b38-402a-921b-979b3c7cbdc4)

We see that the reduced data looks relatively similar to a standard gaussian vector.

### Designing the test

We now assume that $\epsilon$ follows $N(0_n, \Sigma)$. Let $C$ be a matrix square root of $\Sigma$, meaning that $C \cdot C^t = \Sigma$, which exists because $\Sigma$ is symmetric and definite positive. Using classical results about gaussian vectors, $C^{-1} \epsilon$ follows $N(0_n, I_n)$.

Therefore, $C^{-1} Y_{norm}^{m} = C^{-1}(Y_{true}^{m} - Y_{true}^{WT}) + C^{-1} \epsilon$ and under the null hypothesis that $Y_{true}^{m} = Y_{true}^{WT}$, $C^{-1} Y_{norm}^{m}$ follows $N(0_n, I_n)$.

In this setting, under the null hypothesis, we have n i.i.d. observation of the random standard gaussian variable $\epsilon^m$. We can thus use the Central Limit Theorem to find a 95% confidence interval of the average, around 0. The probability of a mutant have the same phenotype as the WT and being out of this interval is 5%. So we use this average to set apart outliers. 
We check that the false positive rate on the WT with our method is around 5%, which is the case.




