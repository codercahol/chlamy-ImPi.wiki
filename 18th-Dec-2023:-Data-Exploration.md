This page describes some exploration of the data- looking at 1D profiles of fluorescence in each well, Fv/Fm for each sample, and finally revisiting the number of empty plates.


# 1. Well intensity lineouts

- The following plots show a 1D line plot of the initial fluorescence intensity, extracted from a horizontal line centered over the peak of each well. They are grouped together according to the plate, so each line is a line plot of the fluorescence of a single mutant. 
- Each plot shows all six treatment conditions for a plate, but since this is the initial fluorescence, the treatment conditions should not have an effect so we would expect all 6 plots to look identical.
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

Some initial observations:

- In some cases there is a clear trend in Fv/Fm with measurement #. For example, with the WT plate, M6 has a consistently higher value than all other plates. Which correlates with a problem we had with the WT cells (there was a problem whith the cells going through the pipeline, S6 plate was punctured and cells where thrown all around the plate prior to replating M6), so there is a high likeliness of M6 cells being in a different physiological state as the others

![2](https://github.com/codercahol/chlamy-ImPi/assets/11088372/dcdd176c-95aa-42b5-8e3d-850d13d762ad)
![3](https://github.com/codercahol/chlamy-ImPi/assets/11088372/629a8c09-7f17-482f-a155-083110a78069)
![4](https://github.com/codercahol/chlamy-ImPi/assets/11088372/56ea2404-d2d6-4028-b309-ad18aa84230e)
![5](https://github.com/codercahol/chlamy-ImPi/assets/11088372/375f89f2-3a6b-4179-a687-aaefc1a2c4c9)
![6](https://github.com/codercahol/chlamy-ImPi/assets/11088372/1c52dbf7-6d84-4d20-a258-555d946dfc04)
![7](https://github.com/codercahol/chlamy-ImPi/assets/11088372/eb12d885-bbab-4970-a555-a672acc7701b)
![9](https://github.com/codercahol/chlamy-ImPi/assets/11088372/484ccc36-5b88-41b7-982c-9bdfc690611d)
![10](https://github.com/codercahol/chlamy-ImPi/assets/11088372/952f847f-9042-4a7c-a681-b2a9b0b3cf90)
![99](https://github.com/codercahol/chlamy-ImPi/assets/11088372/6bf9a155-a6ae-4aae-a218-b0bc5a13c72f)



# 3. Single-well intensity histograms

This animation loops over every plate, and plots a combined intensity histogram from all 384 wells on that plate. In other words, after splitting the original image into 384 small well images, we then compute the intensity histogram (using all 88/168 time points), and overlay all these histograms on the same axis. 

This is good to sanity check the thresholding and check for anomalous data. You can also nicely observe the separation between the blank wells and the non-blank wells. The individual plots are also shown after the animation for completeness.

![output](https://github.com/codercahol/chlamy-ImPi/assets/11088372/03c996d0-bb03-4340-9cd6-8612a2fc072f)

![20231016 99-M5 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/9906fdc7-9edc-450f-ac53-91fde5e25732)
![20231018 2-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e60d28ab-8326-4657-be0e-6eb534f65260)
![20231020 2-M3 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e49a9a02-93c1-44a7-8e41-b3ca5aa3333d)
![20231021 2-M4 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/0c142065-ae3b-4369-bc74-b19c9905dc76)
![20231023 2-M6 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/aa9e8989-cfce-4d1b-94ef-8adb3b32078c)
![20231024 3-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/fedc2031-ca72-4d9d-b077-8cb83012e220)
![20231025 3-M2 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/584ea8d9-ca34-4043-b8f4-e8fb79bbc06f)
![20231026 3-M3 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e3cf72c7-1e08-4637-af27-a02de9723f74)
![20231027 3-M4 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/4e0113e9-26fd-400e-8994-0fb5aca91926)
![20231029 03-M6 30s-30s_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/2f05208d-880b-428f-9acf-7e458b8cb645)
![20231031 4-M2 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7103e24f-d5d7-4cc7-bcae-4862ddad01a2)
![20231101 4-M3 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/6831daac-3b17-4bb9-9f96-31c4a763abff)
![20231102 4-M4 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/58a5e8d9-6388-41fe-a8c1-62ebe8f5d941)
![20231103 4-M5 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/ef49278f-4c7b-446a-a362-882d2c67509e)
![20231104 4-M5 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/61855f2f-8cd1-426c-9144-fdd631023939)
![20231105 5-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/75dc356d-bbb4-4f9d-b7ec-b7b242e8efc8)
![20231106 5-M2 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/ff26e8c2-bfd6-4f60-b6d2-ae660c55676c)
![20231107 5-M3 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/e6b53b90-4d2b-4e95-b198-a827cbca67a5)
![20231108 5-M4 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/12ba0a7a-d994-4048-a9ce-4c311dd855f8)
![20231109 5-M5 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/fcfcd169-e9f9-433d-9395-1af4b266b835)
![20231110 5-M6 30s-30s_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7930ad13-e10d-4960-b9a6-f9afc4f0664c)
![20231111 6-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/4a7d03df-5813-4cff-ba65-c372db7fcb18)
![20231112 6-M2 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/07c9a1dd-5439-4841-98bc-c670c3a4b54d)
![20231113 6-M3 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/fd88260b-e472-4055-afbe-aff8cc6828ea)
![20231114 6-M5 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/106cffa2-73e9-45df-ae1d-a13caa5d78a5)
![20231115 6-M6 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/05d2dbcc-b1fa-4b38-859d-e3b09c812f44)
![20231116 6-M4(backup) 30s-30s_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/830babd3-087f-40e4-a5e0-f7fdf42a5624)
![20231117 7-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/ac392b91-a5de-46d1-959a-ee55551ae280)
![20231118 7-M2 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/4bfa387c-7884-4269-9481-2f9b17fe4fe6)
![20231119 07-M3 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/64954c04-81a0-4807-b5c8-af5319b2d93a)
![20231120 7-M4 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/8774e34d-3f20-4bfa-beef-1f6bb432f383)
![20231121 7-M5 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/fa15d92e-c3e3-4f8b-88d9-8139e3db7623)
![20231122 7-M6 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/697e89a5-99f5-47b0-a663-90dcc8c37fab)
![20231201 99-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/8fa92a16-9dd4-4171-8b0a-3a1780b8d57c)
![20231202 99-M2 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/1d869e1c-1852-41a8-bb59-2417dac496aa)
![20231203 99-M3 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/378e2336-5bea-4d83-a580-3dbfecf35d64)
![20231204 99-M4 2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/324d61ef-8637-4f52-a1f1-637dae9e61cb)
![20231205 99-M5 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7451c295-042b-4909-9586-0519ee119ec0)
![20231206 99-M6 30s-30s_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/a97ebfe4-82b6-48ed-abc6-8e9585f10a8e)
![20231209 9-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/5719faa5-0769-48dd-8d79-52b0009d74f8)
![20231210 10-M2 20h HL_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d124c2a2-5f16-4691-993a-7a95ef84e740)
![20231211 9-M3 20h ML_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/3ffe6363-0c80-4650-bccd-a9f71b797a57)
![20231213 9-M5_2h-2h_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/adbb9d76-c3cd-4c4a-980c-160b93192393)
![20231214 9-M6 10min-10min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/099ca5b3-19f8-4e25-b0bd-af7ee40b47ad)
![20231215 10-M1 1min-1min_well_hists](https://github.com/codercahol/chlamy-ImPi/assets/11088372/17b57f6d-3a86-43e7-a5d6-7f3d0c2786ca)
