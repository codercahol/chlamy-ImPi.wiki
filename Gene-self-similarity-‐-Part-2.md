# Introduction

We have already emphasized the issue that among one gene, the mutants may behave relatively different. This is troubling because eventually, our goal is to compare the role of different genes. This is the case for a lot of reasons, one of them is the fact that sometimes, the mutation hasn't knocked out the gene because of its location. We therefore have to find a way to "flag" the mutants that are significantly different from the rest of the other mutants for the same gene. 

# Intra-gene pairwise distances

We want to understand the distribution of the pairwise distances among WT first in order to set an appropriate threshold that would allow us to say that a certain mutant is significantly farther from the rest, within a gene.

To do this, we compute these pairwise distances on the raw data for the WT for every plate to avoid adding the batch effect. 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/bafa8e29-0ac5-4df5-9fe4-f1bc40c0394f)

# Flagging process

We then find the 95% percentile of this distribution. This allows us to fix a distance threshold between two time-series and assume that they represent the same phenotype, the difference being attributed to noise.

We compute the pairwise distances within a gene in the centered data and to decide which mutants to flag we check for each of them if they are closer (than the threshold) to 2/3 of the rest of them. The rationale behind using this 2/3 proportion is that for many genes, we have three mutants so if 2 represent the "true" phenotype and one is, for some reason, different, this one only will be flagged and we can then average the two remaining.

Here is an illustration of the process for Cre09.g400850 in 20h HL : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/2dd49d7e-2d8d-4b83-abc8-b8cbc2313354)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/2810fff5-b6b6-445f-b3be-afa138a3fe0c)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/709dd0fa-b57f-4710-9c85-92240289d621)

# Gene averaging

Since we have flagged the mutants that do not represent the "real" phenotype of the gene they are associated to, the rest of them have the same "$Y(II)_true$". Therefore, we can get a better estimate of the true phenotype by averaging the remaining mutants by gene. Whatever model we use for epsilon, this will reduce the variance, and thus the noise of each gene real phenotype.

It also allows us to focus on grouping genes and biological functions together rather than mutants that do not hold a lot of biological meaning.










