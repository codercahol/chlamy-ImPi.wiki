# Spatial distribution of Fv/Fm

We want to check that within each colony, the Fv/Fm value isn't varying by a lot across pixels inside our mask.

I've generated a big image from each plate showing the per-pixel Fv/Fm, using the standard 3-sigma masking approach. All pixels outside the mask (background pixels) are just colored white in these images. Images from all plates are shown at the end of this mini write up.

- Overall the value is pretty consistent within a colony - approximately within 0.05 of the colony average
- Sometimes Fv/Fm tends to get larger at the outside of a colony, where intensities are lower
- These images are also good to see the shape of the mask. Sometimes, the mask (and hence the intensities) are smaller around the outside of the plate.

I also computed the standard deviation of the Fv/Fm values for each colony, and then averaged them across all colonies on each plate, resulting in a single number describing the average standard deviation of Fv/Fm within each colony on a single plate. 

![image](https://github.com/codercahol/chlamy-ImPi/assets/11088372/8462fa06-8e1f-49d4-b361-0523767f818b)

- In general, the standard deviation of Fv/Fm is 0.01, which I think is very good.
- One plate has a significantly lower average standard deviation, which is 99-M2 (0.05). 99-M1 and 99-M6 are also lower. 

Many images now follow, ordered by plate:

![20231018 2-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/4824900e-d3e3-4261-ab2a-4c0a27d7c929)
![20231021 2-M4 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/39f9a0a9-b018-4f4a-9588-5122131f5ae4)
![20231023 2-M6 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/be1918f6-6c28-4c34-a586-fbd937938ce5)
![20231024 3-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/72f5acf1-7611-47e4-93a8-ad1067c6b750)
![20231025 3-M2 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/431df4e2-811e-4141-9fe1-87605905c82b)
![20231026 3-M3 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/9062ba77-828e-425a-b69c-df35a79425b7)
![20231027 3-M4 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/75190698-feb5-4f64-8402-2d10a213558d)
![20231029 03-M6 30s-30s](https://github.com/codercahol/chlamy-ImPi/assets/11088372/1e0b4f6c-37b6-49ed-9458-2c1743e2a263)
![20231031 4-M2 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/5b477009-5964-4d6c-9308-9a3d3dd1def9)
![20231101 4-M3 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/f470e563-c43a-4106-8d31-38d282ada145)
![20231102 4-M4 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d09136d6-4b51-4a38-9ab7-ec5c71c6dcb2)
![20231103 4-M5 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/1be3b7aa-81a2-4377-a16c-eded52b5487b)
![20231104 4-M5 10min-10min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/b2b69f8d-8ea1-4adb-afd8-e9bae9ab7333)
![20231105 5-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/dbeb89e9-d4d7-444a-962a-321cc5dd67f4)
![20231106 5-M2 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/0ee6e2e1-f5a1-4833-a7b7-35d1a1f4e3d8)
![20231107 5-M3 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/0e74aeee-f577-4b92-bb08-6c121a61d752)
![20231108 5-M4 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d9f28b74-18e7-44cc-a8d4-394ca860fc8f)
![20231109 5-M5 10min-10min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/9b87ff56-62af-46da-8dac-bd270b050f4a)
![20231110 5-M6 30s-30s](https://github.com/codercahol/chlamy-ImPi/assets/11088372/7af46f58-24c3-4cea-85a3-0973ee9516a1)
![20231112 6-M2 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/260d7a2b-16b5-43f7-8176-36d666ef2f86)
![20231113 6-M3 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/cbd3ad44-7b16-48ae-bc75-d6e9ecfd91f3)
![20231114 6-M5 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/91c09ec2-d74e-49ae-90d2-c41c9a711ebf)
![20231115 6-M6 10min-10min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/3359102b-08db-4d25-987a-f6cdca25d61a)
![20231116 6-M4(backup) 30s-30s](https://github.com/codercahol/chlamy-ImPi/assets/11088372/238fba0f-c3b7-4c6c-8244-8134b5c6b42b)
![20231117 7-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/f434c3b5-e067-4f8e-ae74-c0014bd7a59a)
![20231118 7-M2 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/da635018-c1d4-4782-a437-fa4b2e7f260d)
![20231119 07-M3 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/773eb53d-37a8-4aba-b749-16dfab60da24)
![20231120 7-M4 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/b0f6184f-bb4d-4213-86e7-2ffcdb16ad21)
![20231121 7-M5 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/1fc08663-2ec4-4f92-8e1a-d7b94a2d0c4d)
![20231122 7-M6 10min-10min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/c8e7d052-3f89-4c71-ad67-bf6a1545c1df)
![20231209 9-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/f97df927-8edd-4411-bd7a-e590a2ee74dc)
![20231211 9-M3 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/0e7ee28f-74b3-42f7-aa23-f03ff33451ff)
![20231214 9-M6 10min-10min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/6daf914a-01da-4698-95be-6ed993dbb12e)
![20231210 10-M2 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/4ee17947-7af6-45b6-8f18-d98807954a83)
![20231215 10-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/20974a71-aeb5-4322-9ce8-4b4b60f308ce)
![20231201 99-M1 1min-1min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/daf3392d-8fae-4f6a-b47a-21308096a43f)
![20231202 99-M2 20h HL](https://github.com/codercahol/chlamy-ImPi/assets/11088372/3341089a-624e-433b-b407-eb50286cab75)
![20231203 99-M3 20h ML](https://github.com/codercahol/chlamy-ImPi/assets/11088372/de34747e-427d-47d3-a454-0c479070f668)
![20231204 99-M4 2h-2h](https://github.com/codercahol/chlamy-ImPi/assets/11088372/3fbbb482-9af2-47c8-ab1c-9c9739222230)
![20231205 99-M5 10min-10min](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d46f69de-a1ce-42b6-9236-68184f29d5f2)
![20231206 99-M6 30s-30s](https://github.com/codercahol/chlamy-ImPi/assets/11088372/d1544110-e3c9-4f9d-a198-2088df0ef2b5)

