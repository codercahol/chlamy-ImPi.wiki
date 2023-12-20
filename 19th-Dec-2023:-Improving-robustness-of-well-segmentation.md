# Description of robustness improvement to well segmentation

In our last meeting we noted a potential flaw in the well segmentation algorithm, where a single well on an otherwise blank row or column would be ignored. I've made some changes to the well segmentation algorithm to address this.

The new function is called `def _filter_spurious_peaks(peaks: list, threshold=0.2) -> tuple[list, float]:` in the codebase.
I've also adjusted the default values of the LoG and peak finder functions.

Here are a couple of examples of the effect of changing the threshold parameter of the LoG algorithm. This finds candidate well centres, which is the basis for the automatic grid detection.

![test2_0 01](https://github.com/codercahol/chlamy-ImPi/assets/11088372/32413528-669a-45c3-a08c-16b10ba8f617)
![test2_0 05](https://github.com/codercahol/chlamy-ImPi/assets/11088372/25ae193b-d326-4c21-92c9-4fe4593ea319)
![test2_0 09999999999999999](https://github.com/codercahol/chlamy-ImPi/assets/11088372/1554d7c8-2751-42ad-91be-271970e2538e)
![test2_0 15000000000000002](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e45604ed-7968-439b-8bc1-1eab212ae2e5)
![test2_0 2](https://github.com/codercahol/chlamy-ImPi/assets/11088372/15a11ca7-4cea-4b9f-9e97-00a67960f6b7)

Question from Adrien:

With these segmentation algorithms, are we able to clearly attribute a label to each well that contains cells for us to put a name on each well correctly? 

I've added a unit test using real data to test the single-well case:

Input image:

![test1](https://github.com/codercahol/chlamy-ImPi/assets/11088372/362852c1-767e-4014-9c1f-28a178ec3f87)

After projecting the peaks to the vertical axis, you get a histogram like this:

![test3](https://github.com/codercahol/chlamy-ImPi/assets/11088372/f6084f16-be6b-4cf4-8abf-c565e4b2eaf3)

I found that the following parameters are robust to a few spurious well detections, and still find the correct 16x24 grid on this test case and all other plates so far

`peak_finder_kwargs={"peak_prominence": 1/25, "filter_threshold": 0.2},
 blob_log_kwargs={"threshold": 0.12},`



