# Introduction

The various approaches we have considered have led to two conclusions. The time-series are too noisy to try clustering on the raw data, or to extract very subtle features, and the two most important features in terms of biological meaning are the average, that characterize how well the mutants performs overall and the slope that characterize how sensitive to a certain condition the mutant is.
This suggests a simple yet more robust feature extraction : the mean of the time-series and the slope of the associated linear regression.

# Feature extraction and PCA

We start by extracting the features on the mutant level data. The data is summed up in this table 
<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>mutant_ID</th>
      <th>plate</th>
      <th>well_id</th>
      <th>mean_y2_20h_HL</th>
      <th>mean_y2_20h_ML</th>
      <th>mean_y2_high_10min-10min</th>
      <th>mean_y2_high_1min-1min</th>
      <th>mean_y2_high_2h-2h</th>
      <th>mean_y2_high_30s-30s</th>
      <th>mean_y2_low_10min-10min</th>
      <th>mean_y2_low_1min-1min</th>
      <th>mean_y2_low_2h-2h</th>
      <th>mean_y2_low_30s-30s</th>
      <th>slope_y2_20h_HL</th>
      <th>slope_y2_20h_ML</th>
      <th>slope_y2_high_10min-10min</th>
      <th>slope_y2_high_1min-1min</th>
      <th>slope_y2_high_2h-2h</th>
      <th>slope_y2_high_30s-30s</th>
      <th>slope_y2_low_10min-10min</th>
      <th>slope_y2_low_1min-1min</th>
      <th>slope_y2_low_2h-2h</th>
      <th>slope_y2_low_30s-30s</th>
      <th>mutated_genes</th>
      <th>GO</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC-4533 (bst4 WT)</td>
      <td>20</td>
      <td>B01</td>
      <td>-0.009797</td>
      <td>0.011986</td>
      <td>NaN</td>
      <td>0.046552</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>0.062051</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>-0.000819</td>
      <td>-0.000448</td>
      <td>NaN</td>
      <td>0.000051</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>0.000126</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CC-4533 (bst4 WT)</td>
      <td>20</td>
      <td>B21</td>
      <td>-0.035841</td>
      <td>-0.026091</td>
      <td>NaN</td>
      <td>-0.009882</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>0.033030</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>-0.001451</td>
      <td>-0.001388</td>
      <td>NaN</td>
      <td>0.000222</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>-0.000405</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CC-4533 (bst4 WT)</td>
      <td>20</td>
      <td>E23</td>
      <td>-0.041810</td>
      <td>-0.008615</td>
      <td>NaN</td>
      <td>0.008853</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>0.037256</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>-0.001303</td>
      <td>-0.001061</td>
      <td>NaN</td>
      <td>-0.000238</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>-0.000392</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CC-4533 (bst4 WT)</td>
      <td>22</td>
      <td>B06</td>
      <td>-0.045971</td>
      <td>-0.083706</td>
      <td>-0.011122</td>
      <td>-0.020310</td>
      <td>-0.014951</td>
      <td>-0.048578</td>
      <td>-0.010728</td>
      <td>0.005304</td>
      <td>0.016054</td>
      <td>-0.028737</td>
      <td>-0.000806</td>
      <td>-0.001183</td>
      <td>-0.000210</td>
      <td>-0.001156</td>
      <td>0.000389</td>
      <td>-0.001257</td>
      <td>-0.000138</td>
      <td>-0.000643</td>
      <td>-0.000926</td>
      <td>-0.000997</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>8166</th>
      <td>bst4:BST4trunc</td>
      <td>22</td>
      <td>I12</td>
      <td>-0.040321</td>
      <td>0.013241</td>
      <td>-0.036010</td>
      <td>-0.033754</td>
      <td>-0.037506</td>
      <td>-0.041622</td>
      <td>-0.027682</td>
      <td>-0.010900</td>
      <td>-0.013915</td>
      <td>-0.035759</td>
      <td>0.000038</td>
      <td>-0.000281</td>
      <td>0.000185</td>
      <td>0.000089</td>
      <td>0.002490</td>
      <td>0.000204</td>
      <td>0.000046</td>
      <td>-0.000031</td>
      <td>0.000908</td>
      <td>-0.000522</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>8167</th>
      <td>bst4:BST4trunc</td>
      <td>22</td>
      <td>P19</td>
      <td>-0.015856</td>
      <td>-0.067083</td>
      <td>-0.054850</td>
      <td>0.024635</td>
      <td>0.036056</td>
      <td>0.005947</td>
      <td>-0.053641</td>
      <td>0.036188</td>
      <td>0.021294</td>
      <td>0.004977</td>
      <td>0.000392</td>
      <td>-0.000245</td>
      <td>0.000316</td>
      <td>0.000488</td>
      <td>0.004036</td>
      <td>0.000287</td>
      <td>0.000108</td>
      <td>0.000107</td>
      <td>0.000176</td>
      <td>-0.000201</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>8168</th>
      <td>empty</td>
      <td>1</td>
      <td>F01</td>
      <td>-0.066531</td>
      <td>-0.072928</td>
      <td>-0.052681</td>
      <td>-0.076680</td>
      <td>-0.063990</td>
      <td>NaN</td>
      <td>-0.057796</td>
      <td>-0.063788</td>
      <td>-0.072342</td>
      <td>NaN</td>
      <td>-0.000481</td>
      <td>0.000051</td>
      <td>-0.001407</td>
      <td>-0.000401</td>
      <td>-0.000826</td>
      <td>NaN</td>
      <td>-0.000723</td>
      <td>-0.000599</td>
      <td>0.000289</td>
      <td>NaN</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
    <tr>
      <th>8169</th>
      <td>empty</td>
      <td>1</td>
      <td>M05</td>
      <td>-0.114444</td>
      <td>-0.128275</td>
      <td>-0.087071</td>
      <td>-0.102684</td>
      <td>-0.106478</td>
      <td>NaN</td>
      <td>-0.087142</td>
      <td>-0.097065</td>
      <td>-0.087711</td>
      <td>NaN</td>
      <td>-0.000429</td>
      <td>-0.000075</td>
      <td>-0.000023</td>
      <td>-0.000354</td>
      <td>-0.001523</td>
      <td>NaN</td>
      <td>-0.000367</td>
      <td>-0.001088</td>
      <td>-0.001700</td>
      <td>NaN</td>
      <td>special_mutant</td>
      <td>[]</td>
    </tr>
  </tbody>
</table>
<p>8170 rows × 25 columns</p>
</div>

We first take a look at the correlation between the different features. 
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/0e6dbd47-c593-4321-9932-47a34d6d6e0d)

We see that the means and the slopes are each very correlated but the mean is much less correlated with the slope. This suggest that PCA is a good approach as it will take those correlations into account to render finer patterns.

Applying PCA on this data yields the following plot where the green points correspond to WT data : 
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/ad2d07c1-0f19-4628-b26e-fd8587226d7b)

We also overlay gene information onto this plot. The mutants with the same color are associated with the same gene : 
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/a0d16821-aa19-4b5a-b6fb-1f5c72d5a280)

We see that they don't necessarily cluster together well but they are usually relatively close, at least along one component.

However, it looks like the first two components of the PCA capture relatively well the similarity between time-series. If you look at a small region, here is what we have : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/061b8869-acae-4d66-920f-574bbf6afca9)

And some of the corresponding mutants : 

![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/62a21bf7-dcb2-4878-ad71-8d11d4103111)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/34c3bf05-3fec-411e-ab3a-4d6f703e407c)
![image](https://github.com/codercahol/chlamy-ImPi/assets/129008603/1b2c786f-ee03-4926-a684-c481782c0cb4)



That's why we decide to apply PCA on the gene level.




