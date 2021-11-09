# HCPD data structure
The data structure of HCPD(HCP Development) is similar to HCP-Adults dataset, however, they use PA(AP) phase encoding direction instead of RL(LR) in HCPD data. The reason why they choose AP(PA) phase encoding direction was descibed in the paper [Extending the Human Connectome Project across ages: Imaging protocols for the Lifespan Development and Aging projects](https://www.sciencedirect.com/science/article/pii/S1053811918318652?via%3Dihub#sec3), if you are interest about it, please see _**3.2. BOLD imaging**_ section. Let's see an example subject of HCPD dataset:
  

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/HCD_sub.png)  

  
For each subject, there are four folders for resting fMRI data, two folders are AP phase encoded and the others are PA phase encoded. Rest1 refers to that those data was scanned in first day, similarly, the Rest2 was scanned in second day. 
