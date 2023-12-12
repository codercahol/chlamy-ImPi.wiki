# Implementation

I've encapsulated the code used to segment multiwell plate images in a separate repo / pip package here: [https://github.com/murraycutforth/segment-multiwell-plate](https://github.com/murraycutforth/segment-multiwell-plate). This code uses some cute image analysis algorithms to automatically find the grid of wells without hard-coding the well size and position.

The rest of the image processing code is in `image_processing.py` here in this repo.


# Results

I downloaded 49 .tif images, equating to about 5GB of image data.

Processing failed on two images: `20231014 99-M3 20h ML` and `20231015 99-M4 2h-2h`. In both cases, when averaging over the stack of images, the grid finder found a 16 x 48 grid, and it looks like multiple plate images are all stacked together, with the plate placed slightly differently?

## 1. Number of wells

All plates (except the 10x24) test plate were automatically detected to have 384 (16x24) wells, showing that the automatic grid finder / segmentation code is working reliably for our plates.

![image](https://github.com/codercahol/chlamy-ImPi/assets/11088372/6ef8267b-c7be-4e56-890d-877dccb7ae37)

For example:

![0_grid](https://github.com/codercahol/chlamy-ImPi/assets/11088372/0730f3fd-7483-482e-aca7-29598b22020f)



## 2. Number of timepoints

TODO


## 3. Number of empty wells

![image](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7c16b7b9-eb34-4380-a9f2-eb7d4b3bbae0)

This seems like a suspiciously high number of empty wells. Looking at the plate with the most empty wells of all, `20231030 4-M1 1min-1min` with 78 empty wells:

The z-averaged (over 328 time points) image is:

![avg](https://github.com/codercahol/chlamy-ImPi/assets/11088372/29e22202-08e1-4865-9151-f9890bb7bf21)

The first time point is:

![0](https://github.com/codercahol/chlamy-ImPi/assets/11088372/31bdb92c-eb1d-4271-a158-bb11afb85494)

The last time point is:

![327](https://github.com/codercahol/chlamy-ImPi/assets/11088372/812bd231-b11f-4a9d-a918-93044a1a8138)

The mask array is:

![mask_array](https://github.com/codercahol/chlamy-ImPi/assets/11088372/06b27343-7adb-49c1-bee0-f372cba96385)

This is again showing the issue where multiple plates are stacked together in one tif image, and so the mask shows the combined number of blanks from two plates by the looks of it.

There is also a single plate with zero blanks: `20231202 99-M2 20h HL`. Examining the z-averaged image:

![avg](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e1f07ef5-957a-4773-bf45-128d081895c5)

This looks correct in that the top left grid cell image is showing some fluorescence. However, the mask threshold is calculated on an assumption that this cell is empty (and so we use it to estimate background noise), so as a result for this plate the threshold is erroneously high so a lot of the valid fluorescent regions are ignored by the mask:

![mask_array](https://github.com/codercahol/chlamy-ImPi/assets/11088372/31c1b75b-75a0-49e8-9c40-c1de18f1b177)


# Conclusions / next steps

TODO
