# Step1: HCPD data structure
The data structure of HCPD(HCP Development) is similar to HCP-Adults dataset, however, they use PA(AP) phase encoding direction instead of RL(LR) in HCPD data. The reason why they choose AP(PA) phase encoding direction was descibed in the paper [Extending the Human Connectome Project across ages: Imaging protocols for the Lifespan Development and Aging projects](https://www.sciencedirect.com/science/article/pii/S1053811918318652?via%3Dihub#sec3), if you are interest about it, please see _**3.2. BOLD imaging**_ section. Let's see an example subject of HCPD dataset:
  

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/HCD_sub.png)  

  
For each subject, there are four folders for resting fMRI data, two folders are **AP** phase encoded and the others are **PA** phase encoded. **REST1**  refers to that those data was scanned in first day, similarly, the **REST2** was scanned in second day. Those nii files and cifti files was prerprocessed by [HCP minimal process pipeline](https://github.com/Washington-University/HCPpipelines). In summary, the file that we got have been removed spatial distortions, realigned volumes to compensate for subject motion, registered to the structural, normalized to MNI space, masked by the data with the final brain mask and projected into the CIFTI grayordinate standard space(91k space). You should notice that 'wm_mean_signal.txt','whole_mean_signal' and 'csf_mean_signal.txt' was caculated by customer(for this instance, me). And the 'confounds_timeseries.tsv' is also caculated by me. If you did not know why we should get those files, please read [fMRI process pipeline : HCP style image dataset HCP_ALL_Family](https://github.com/zaixulab-CIBR/utils/wiki/fMRI-process-pipeline-:-HCP-style-image-dataset-HCP_ALL_Family#-hcp-young-adult-dataset).  

For task fMRI, HCPD have three types tasks, they are Guessing(GUESSING), Go/NoGo (CARIT), and Emotion（EMOTION)  
![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/HCPD_task.png).   

The details of task is described in [The Lifespan Human Connectome Project in Development: A large-scale study of brain connectivity development in 5–21 year olds](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6416053/). In summary, the acquisition parameters for tfMRI and rfMRI are identical, and we also download the minimal process task fMRI data (same as resting fMRI data).  

# Step2: Convert HCPD data into BIDS  
Considering for the standard process of fMRI data, we use the fMRIPrep and XCP-ABCD tools to process the fMRI data of HCP. However, we need convert the HCP style dataset into the BIDS structure becasue of the input restriction of XCP-ABCD. That is the reason why we look through the HCP style datasets firstly. The BIDS standard structure aims to organise and describe neuroimaging data in a uniform way to simplify data sharing through the scientific community. Let's convert the HCPD dataset into BIDS structure directly(If you don't familiar with BIDS, please read [fMRI process pipeline: fMRI preprocess steps and tools](https://github.com/zaixulab-CIBR/utils/wiki/fMRI-process-pipeline:-fMRI-preprocess-steps-and-tools) and [fMRI process pipeline : HCP style image dataset HCP_ALL_Family](https://github.com/zaixulab-CIBR/utils/wiki/fMRI-process-pipeline-:-HCP-style-image-dataset-HCP_ALL_Family) ).  

Here, we use python to do all steps. First, we can check the file status by using _**os**_ and _**pandas**_.
```
data_recommnd = '/HCPD/rfMRI_PrepRecommand_Package_1188937/fmriresults01/'
data_unpre = '/HCPD/rfMRI_PrepUnclean/'
data_re_list = os.listdir(data_recommnd)
da_unpre_list = os.listdir(data_unpre)
data_all_have = list(set(da_unpre_list).intersection(set(data_re_list)))
runs = ('rfMRI_REST1_AP','rfMRI_REST1_PA','rfMRI_REST2_AP','rfMRI_REST2_PA')
time = 1
for name in data_all_have:
    data_sub_re = os.path.join(data_recommnd,name,'MNINonLinear/Results')
    data_sub_unpre= os.path.join(data_unpre,name,'MNINonLinear/Results')
    for run in runs:
        data_sub_re_run = os.path.join(data_sub_re,run)
        data_sub_unpre_run = os.path.join(data_sub_unpre,run)
        motion_txt = os.path.join(data_sub_re_run,'Movement_Regressors.txt')
        rms_txt = os.path.join(data_sub_re_run,'Movement_RelativeRMS.txt')
        nii_file = os.path.join(data_sub_unpre_run,run+'.nii.gz')
        cii_file = os.path.join(data_sub_unpre_run,run+'_Atlas.dtseries.nii')
        msm_file = os.path.join(data_sub_unpre_run,run+'_Atlas_MSMAll.dtseries.nii')
        all_file_list = {'subname':name,
                        'runs':run,
                        'motion_txt':motion_txt,
                        'nii_file':nii_file,
                        'cii_file':cii_file,
                        'msm_file':msm_file,
                        'rms_txt':rms_txt}
        
        if time==1:
            all_file_df = pd.DataFrame(all_file_list,index=[0])
            all_file_df = all_file_df.assign(motion_txt_exists = lambda dataframe: dataframe['motion_txt'].map(
                lambda motion_txt: True if os.path.isfile(motion_txt) else False)).assign(
                nii_exists = lambda dataframe: dataframe['nii_file'].map(
                lambda nii_file: True if os.path.isfile(nii_file) else False)).assign(
                cii_exists = lambda dataframe: dataframe['cii_file'].map(
                lambda cii_file: True if os.path.isfile(cii_file) else False)).assign(
                msm_exists = lambda dataframe: dataframe['msm_file'].map(
                lambda msm_file: True if os.path.isfile(msm_file) else False)).assign(
                rms_exists = lambda dataframe: dataframe['rms_txt'].map(
                lambda rms_txt: True if os.path.isfile(rms_txt) else False))            
        else:
            tmp_file_df = pd.DataFrame(all_file_list,index=[0])
            tmp_file_df = tmp_file_df.assign(motion_txt_exists = lambda dataframe: dataframe['motion_txt'].map(
                lambda motion_txt: True if os.path.isfile(motion_txt) else False)).assign(
                nii_exists = lambda dataframe: dataframe['nii_file'].map(
                lambda nii_file: True if os.path.isfile(nii_file) else False)).assign(
                cii_exists = lambda dataframe: dataframe['cii_file'].map(
                lambda cii_file: True if os.path.isfile(cii_file) else False)).assign(
                msm_exists = lambda dataframe: dataframe['msm_file'].map(
                lambda msm_file: True if os.path.isfile(msm_file) else False)).assign(
                rms_exists = lambda dataframe: dataframe['rms_txt'].map(
                lambda rms_txt: True if os.path.isfile(rms_txt) else False))   
            all_file_df = all_file_df.append(tmp_file_df,ignore_index=True)
        time = time+1
all_file_df.to_csv('HCP_D_all_sub_file_summary.csv')
```  
  
And then, we can use the **rms_txt** to control the motion quality of resting fMRI data by such rules:  

(1) mean FD exceeded 1.5 times the inter-quartile range of the distribution  
(2) Individual scans were also excluded if more than 25% of frames exceeded 0.2mm frame-wise displacement(Jekinson FD).  
```
all_file_df['rms_mean'] = ''
all_file_df['rms_valid'] = ''
all_file_df['rms_above_25'] = '' #25 actually means 0.25mm
all_file_df['rms_above_25_valid'] = ''
for (num_row,j) in zip(np.arange(0,all_file_df.shape[0]),trange(all_file_df.shape[0])):
    if all_file_df.loc[num_row,['rms_exists']].values[0]==True:
        file_name = all_file_df.loc[num_row,['rms_txt']].values[0]
        data_rms = pd.read_csv(file_name)
        mean_rms = np.nanmean(data_rms.to_numpy())
        valid = True if mean_rms > 0.2 else False
        ab_25 = sum(data_rms.to_numpy()>0.2)/len(data_rms.to_numpy())
        valid_ab_25 = True if ab_25 > 0.25 else False
        #ab_25 = sum(data_rms.to_numpy()>0.25)
        #valid_ab_25 = True if ab_25 > 20 else False
        all_file_df.loc[num_row,['rms_mean']] = mean_rms
        all_file_df.loc[num_row,['rms_valid']] = valid
        all_file_df.loc[num_row,['rms_above_02']] = ab_25
        all_file_df.loc[num_row,['rms_above_02_valid']] = valid_ab_25
```

The rules of motion control based on those two papers, [Dynamic expression of brain functional systems disclosed by fine-scale analysis of edge time series](https://direct.mit.edu/netn/article/5/2/405/97538) and  [Edge-centric functional network representations of human cerebral cortex reveal overlapping system-level architecture](https://www.nature.com/articles/s41593-020-00719-y). Those paper are high impact papers and also accepted by experts in neuro-image field.
