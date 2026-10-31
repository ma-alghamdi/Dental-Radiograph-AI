# 数据集名称

​		This is a Multi-Center Dental Panoramic Radiography Image Dataset for Impacted Teeth, Periodontitis, and Dental Caries. Our dataset was collected from different hospitals, we hoped that the dataset can be used for domain generalization, domain adaptive algorithms and other algorithms. Datasets are grouped according to different tasks.

## Images and ground truths

​		A total of 2555 panoramic films were diagnosed with impacted teeth, encompassing supernumerary teeth in the upper anterior teeth area, impacted third molars, and other embedded impacted teeth. 2735 panoramic films were diagnosed with periodontitis. Regarding caries, a total of 1246 panoramic films were identified to contain carious lesions.

![image-20231108201853995](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\image-20231108201853995.png)

## Segmentation

​		The datasets of the three centers are divided according to the Table below, test2 and the training set are from the same center, and the remaining three are cross-center testsets from different centers.

|                | Train group | test1 group | test2 group | test3 group | test4 group | Total |
| :------------: | ----------- | ----------- | ----------- | ----------- | ----------- | ----- |
| Impacted teeth | 2000        | 280         | 210         | 36          | 41          | 2567  |
| Periodontitis  | 2000        | 320         | 297         | 50          | 69          | 2736  |
| Dental caries  | 940         | 134         | 110         | 40          | 53          | 1277  |
|     Total      | 4940        | 734         | 617         | 126         | 163         | 6580  |

## Classification

​		Datasets were combined and randomly divided into two mutually exclusive sets for classification tasks - the training group (consisting of 4604 images) and the testing group (consisting of 1976 images) with a 7:3 ratio according to the table below.

|                | Train group | Test group | Total |
| -------------- | ----------- | ---------- | ----- |
| Impacted teeth | 1797        | 770        | 2567  |
| Periodontitis  | 1915        | 821        | 2736  |
| Dental caries  | 894         | 383        | 1277  |
| Total          | 4606        | 1976       | 6580  |

## Please refer to our paper if you use our datasets, thanks.



## Acknowledgement

​		This study was supported by the National Natural Science Foundation of China under Grant 81571836 and KKA309004533 (Computer and Information Technology, Beijing Jiaotong University); Key Research and Development Plan of Ningxia Autonomous Region under Grant 2023BEG02036. We acknowledge all dentists who assisted us with the manual annotations.