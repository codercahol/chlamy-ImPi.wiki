### Introduction

Now that we have adopted the following model : $Y(II)^m_{obs} = Y(II)^m_{true} + \delta_b + \epsilon^m$

with $\epsilon$ a gaussian vector, we have to understand a bit better the structure of epsilon to determine which mutants behave significantly different from the WT and which differences can be attributed to the error modeled by $\epsilon$.

### Estimating $\epsilon$

We can visualize $\epsilon$ by plotting $Y(II)^WT_{norm}$ : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/97fc04b0-18d0-4530-b531-30f5ad2de982)

This plot shows that $\epsilon$ cannot be perfectly modeled (as it is often done) by simple independent gaussian errors with same variance, ie with a covariance matrix $\Sigma = \sigma^2 I_n$, where $n$ is the number of time-points.

Indeed, the trajectories show patterns, meaning that although $\epsilon$ is centered around 0, the errors are correlated with each other, ie if a WT starts higher than the average trajectory, it is likely to stay higher.

We can visualize the covariance matrix by estimating it with the empirical estimator, which yields the following matrices : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/6139e8b7-e8d1-473a-bfff-abac8303ee17)

