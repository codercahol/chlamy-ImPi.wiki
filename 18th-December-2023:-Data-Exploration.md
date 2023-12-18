This page describes some exploration of the data- looking at 1D profiles of fluorescence in each well, Fv/Fm for each sample, and finally revisiting the number of empty plates.


# 1. Well intensity lineouts

- The following plots show a 1D line plot of the initial fluorescence intensity, extracted from a horizontal line centered over the peak of each well. They are grouped together according to the plate, so each line is a line plot of the fluorescence of a single mutant. 
- Each plot shows all six growth conditions for a plate, but since this is the initial fluorescence, the growth conditions should not have an effect so we would expect all 6 plots to look identical.
- We would also expect all lines on the WT plate (99) to be identical. There does appear to be less variation on this plate compared to others.
- This is also handy to help understand our thresholding method

![3](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7d6be726-0e30-4708-968e-bf47e3cd84ec)
![4](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7ffd198a-abbb-4e6e-a12b-c17cd9c27d35)
![5](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d0e10c86-3ec8-4375-976b-481fab592697)
![6](https://github.com/codercahol/chlamy-ImPi/assets/11088372/45300a10-d754-407e-ac88-775e628b8c8c)
![7](https://github.com/codercahol/chlamy-ImPi/assets/11088372/60518f69-8230-483a-91c8-57188d43bd7a)
![9](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d8ba48c7-c1d4-4795-bbd6-4ff2e5ad424b)
![10](https://github.com/codercahol/chlamy-ImPi/assets/11088372/20995c64-8901-44a5-91a8-56b85ea1d502)
![99](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e7024c35-a4d1-475c-a1ae-edb9c9767843)


# 2. Initial Fv/Fm calculations

These measurements were obtained using the original thresholding method (mean + 3 * sigma) with the addition of a morphological opening step to smooth the mask. Fluorescence intensity was then averaged over the mask region. I have generated a large plot for each plate, which will take some explanation.

- The top scatter plot shows the Fv/Fm value for each well in the plate (flattened to a list of 1, 2, ..., 384 wells) colored according to measurement number (M1, M2, ..., M6).
- The middle bar plot shows the standard deviation of the Fv/Fm values for each sample. In other words, how varied this value is for each sample. Ideally it should be zero?
- The lower plot is the least obvious. This is the trend in Fv/Fm for each sample across the six measurements. This is obtained using a linear regression to the six measurements when they are ordered. The height of the bar for a given sample indicates the change in Fv/Fm as we go from MX to M(X+1). Again, in an ideal world these would all be zero, since Fv/Fm should not change across measurements of the same plate with different growth conditions.

TODO: plots to be added


# 3. Number of blank wells

TODO
