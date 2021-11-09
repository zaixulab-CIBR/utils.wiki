# Step1: HCPD data structure
The data structure of HCPD(HCP Development) is similar to HCP-Adults dataset, however, they use PA(AP) phase encoding direction instead of RL(LR) in HCPD data. The reason why they choose AP(PA) phase encoding direction was descibed in the paper [Extending the Human Connectome Project across ages: Imaging protocols for the Lifespan Development and Aging projects](https://www.sciencedirect.com/science/article/pii/S1053811918318652?via%3Dihub#sec3), if you are interest about it, please see _**3.2. BOLD imaging**_ section. Let's see an example subject of HCPD dataset:
  

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/HCD_sub.png)  

  
For each subject, there are four folders for resting fMRI data, two folders are **AP** phase encoded and the others are **PA** phase encoded. **REST1**  refers to that those data was scanned in first day, similarly, the **REST2** was scanned in second day. Those nii files and cifti files was prerprocessed by [HCP minimal process pipeline](https://github.com/Washington-University/HCPpipelines). In summary, the file that we got have been removed spatial distortions, realigned volumes to compensate for subject motion, registered to the structural, normalized to MNI space, masked by the data with the final brain mask and projected into the CIFTI grayordinate standard space(91k space). You should notice that 'wm_mean_signal.txt','whole_mean_signal' and 'csf_mean_signal.txt' was caculated by customer(for this instance, me). And the 'confounds_timeseries.tsv' is also caculated by me. If you did not know why we should get those files, please read [fMRI process pipeline : HCP style image dataset HCP_ALL_Family](https://github.com/zaixulab-CIBR/utils/wiki/fMRI-process-pipeline-:-HCP-style-image-dataset-HCP_ALL_Family#-hcp-young-adult-dataset).  

For task fMRI, HCPD have three types tasks, they are Guessing(GUESSING), Go/NoGo (CARIT), and Emotion（EMOTION)  
![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/HCPD_task.png).   

The details of task is described in [The Lifespan Human Connectome Project in Development: A large-scale study of brain connectivity development in 5–21 year olds](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6416053/). In summary, the acquisition parameters for tfMRI and rfMRI are identical, and we also download the minimal process task fMRI data (same as resting fMRI data).  

# Step2: Convert HCPD data into BIDS  
Considering for the standard process of fMRI data, we use the fMRIPrep and XCP-ABCD tools to process the fMRI data of HCP. However, we need convert the HCP style dataset into the BIDS structure becasue of the input restriction of XCP-ABCD. That is the reason why we look through the HCP style datasets firstly. The BIDS standard structure aims to organise and describe neuroimaging data in a uniform way to simplify data sharing through the scientific community. Let's convert the HCPD dataset into BIDS structure directly(If you don't familiar with BIDS, please read [fMRI process pipeline: fMRI preprocess steps and tools](https://github.com/zaixulab-CIBR/utils/wiki/fMRI-process-pipeline:-fMRI-preprocess-steps-and-tools) and [fMRI process pipeline : HCP style image dataset HCP_ALL_Family](https://github.com/zaixulab-CIBR/utils/wiki/fMRI-process-pipeline-:-HCP-style-image-dataset-HCP_ALL_Family) ).



