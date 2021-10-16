# Step 1 : Familiar with HCP style datasets
The Human Connectome Project (HCP) has tackled one of the great scientific challenges of the 21st century: mapping the human brain, aiming to connect its structure to function and behavior. The ‘HCP-style’ neuroimaging approach has being applied to a new generation of studies. Our lab has downloaded the Lifespan Young Adult HCP dataset and the Lifespan Human Connectome Project Aging dataset. 

## * HCP Young Adult dataset
we have all data from HCP Young Adult dataset, which including sMRI, task-fMRI and dMRI. The data structure as follow:

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/raw_data_struct.png)

Overall, we have 1080 subjects, but not all subjects complete for all modalities. The orignal file was compressed for each subject, so we need to unzip each file for further processing.

`ls -d /HCP_orgin_data_dir/Language_Task_fMRI_Preprocessed/*_3T_tfMRI_LANGUAGE_preproc.zip > /HCP_ALL_family_process_dir/code/language_file_sub.txt`  

> we can use follow command to unzip each subject(otherwise, you can use MATLAB or python or whatever you familair language to do it)
```
cd /HCP_ALL_family_process_dir/code/

sh unzip_fie.sh
```
> the unzip_file.sh as follows:
```
mkdir /HCP_unzip_data_dir/Language_Task_fMRI_Preprocessed
for file in `cat language_file_sub.txt`
do
  unzip -q -d /HCP_unzip_data_dir/Language_Task_fMRI_Preprocessed ${file}
  echo $file
done 
```
> you can write a for loop to unzip all modality file for each subjects or excute above script for each modality

this unzip step will take a long time to do and you can use GNU Parallel to speed it or screen to make it excute silencely.
> for example,you can typo like follows to do it:
```
cd /HCP_ALL_family_process_dir/code/
screen 
sh unzip_fie.sh
```
> and then you can first press "**ctrl+A**" and then press "**D**" to leave it. 

After you unzip all modality of HCP_ALL_family dataset, you can give a through to the image store structure of one subject because of the standard orginazition of the HCP style datasets.

We use a example subject from tfMRI_LANGUAGE task to explain the store structure, and the rest fmri data was stored as same as task fmri. However, the rest fmri dataset did not have the EVs folder caused by no event were shown to subjects (obviously, there are no task).

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/sub_struct.png)

the Results folder contains LR scans and RL scans fmri data, which have been processed by HCP minimal preprocess pipeline, if you did not familiar with HCP pipeline, please read follow artical:

[HCP minimal preprocess pipeline ](https://www.sciencedirect.com/science/article/pii/S1053811913005053?via%3Dihub)

In summary, the file that we got have been removed spatial distortions, realigned volumes to compensate for subject motion, registered to the structural, normalized to a global mean, masked by the data with the final brain mask and projected into the CIFTI grayordinate standard space(91k space). If you don't familair with the CIFTI file format, please check follow website:  

[ Brainordinate and CIFTI file ](https://wiki.humanconnectome.org/display/WBPublic/Workbench+Glossary)  

[ ciftiTools ](https://github.com/mandymejia/ciftiTools)

So, we need to do post-process to denoise the fMRI data. The post-process almost for resting fmri data, but some times, we need to regress the task information (which has been recorded as the time onset and duration stored in EVs folder) from task fmri data and regard it as resting state. We can talk about it in later. 
> Now, we can take a look into the LR scans and RL scans folder:

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/sub_fmri_folder_struct.png)

we can see the only difference between the RL and LR folder is the phase encode direction of fmri scans, if you are curious about the affects of phase ecode on fMRI data, pleas check follow links:
[How do you pick which anatomic direction to use for frequency- or phase-encoding? ](http://mriquestions.com/choosing-pefe-direction.html)
and this artical:[Effect of phase-encoding direction on group analysis of resting-state functional magnetic resonance imaging](https://onlinelibrary.wiley.com/doi/10.1111/pcn.12677)  

The most important files for fMRI data (both task and resting data)including:  
1. **Movement_Regressors.txt**,  
2. **Movement_RelativeRMS.txt**,   
3. **tfMRI_LANGUAGE_RL.nii.gz**, 
4. **tfMRI_LANGUAGE_RL_Atlas_MSMAll.dtseries.nii**,  
5. **tfMRI_LANGUAGE_RL_Atlas.dtseries.nii**  

the Movement_AbsoluteRMS_mean.txt contains 12 variables. The first six variables(trans_x,y,z(mm) and rotation_x,y,z(deg) ) are the motion parameters estimates from a rigid-body transformation to [the SBRef image](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3720828/) acquired at the start of each fMRI scan. The second six variables are temporal derivatives of those motion parameters. If you did not famlilar with motion detection and correction for fMRI data, please read follow papers and more paper related to this topic (motion control is very important for fMRI research, you can search more paper which wrote by Power, Theodore D. Satterthwaite and so on):  

[Motion Artifact in Studies of FunctionalConnectivity: Characteristics and MitigationStrategies](https://onlinelibrary.wiley.com/doi/epdf/10.1002/hbm.23665)  

[An improved framework for confound regression and filtering for control of motion artifact in the preprocessing of resting-state functional connectivity data](https://doi.org/10.1016/j.neuroimage.2012.08.052)  
  
the Movement_RelativeRMS.txt contains an estimate of frame-to-frame displacement for each run, which is RMS (root-mean squared) displacement during realignment using MCFLIRT, if you are familiar with **Power FD**, you will notice that that FD values are approximately twice as large as the “relative RMS” measure. For more sepcific information, please check above articles.  
  

the tfMRI_LANGUAGE_RL.nii.gz is the minimal preprocessed volume fmri data and both the tfMRI_LANGUAGE_RL_Atlas.dtseries.nii and tfMRI_LANGUAGE_RL_Atlas_MSMAll.dtseries.nii are grayordinate space fmri data, the difference between them can be found in such paper and website:  

[MSM: A new flexible framework for Multimodal Surface Matching](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5991912/)

[MSM: a cortical surfaces registration tool](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MSM)

those five files are necessary for future process. If you interested in the other files, please read follow website：  

[HCP 1200-subjects-data-release](https://www.humanconnectome.org/study/hcp-young-adult/document/1200-subjects-data-release)

Besides the fmri data, we also need to use the Structural MRI data for each subject. So, let's take a look on a structural MRI folder of example subject.

![](https://github.com/zaixulab-CIBR/utils/blob/main/picture/sbu_structure_folder.png)

we should use the files in **MNINonLinear** folder, and the surf file including Thickness, curvature,SmoothedMyelinMap and other surface file from freesufer can be found in the **MNINonLinear** folder, and the **fsaverage_LR32k** folder contains all file were registered into fsLR_32k space. What we need is the _**wmparc.2.nii.gz**_ image, which stored in **ROIs** folder and it contains the label of whiter mask and CSF mask. If you don't know why we need the WM mask and CSF mask, please check follow website:  

[perform aCompCor on HCP data](https://mandymejia.com/2021/01/29/how-to-perform-compcor-on-hcp-fmri-data-in-r/)  
  
we can use the wmparc.2.nii.gz file to extract the signal of Whiter matter and CSF for each subject , and save them in txt file for future process. I use fslmaths calculate the mask files of WM and CSF from wmparc.2.nii.gz based on labels from Dr. Eleftherios Garyfallidis and Dr. Matthew Glasser.   
```
fslmaths wmparc.2.nii.gz -thr 3000 -uthr 4035 -bin wm_mask_tmp1.nii.gz

```



Now, we have a sample understanding about HCP-style image and the structure of the storage of HCP datasets. Next, we will move on what is BIDS protocal and how to prepare files for post-denoise.

# Step2: Convert the HCP style dataset into the BIDS structure

Considering for the standard process of fMRI data, we use the [fMRIPrep](https://fmriprep.org/en/stable/usage.html) and [XCP-ABCD](https://xcp-abcd.readthedocs.io/) tools to process the fMRI data of HCP. However, we need convert the HCP style dataset into the BIDS structure becasue of the input restriction of XCP-ABCD. That is the reason why we look through the HCP style datasets firstly. The BIDS standard structure aims to organise and describe neuroimaging data in a uniform way to simplify data sharing through the scientific community. Let's look at the BIDS structure first and next to convert the HCP Young Adult dataset into BIDS structure.If you want to learn BIDS, please check this website [bids-standard Tutorials](https://github.com/bids-standard/bids-starter-kit/wiki/Tutorials). Here, we just introduce some basic rules in BIDS and give some useful example.


>  Overall， these are the three main types of files you'll find in a BIDS dataset:

1. `.json` files that contain `key: value` metadata
2. `.tsv` files that contain tables of metadata
3. Raw data files (e.g., `.jpg` files for images or `.nii.gz` files for fMRI data.)

These three types of files are organized into a hierarchy of folders that have specific naming conventions, that would be explianed in follow text:   


There are four main levels of the folder hierarchy, these are:
```
project/
└── subject
    └── session
        └── datatype
```
With the exception of the top-level `project` folder, all sub-folders have a specific structure to their name (described below). Here's an example of how this hierarchy looks:

```
myProject/
└── sub-01
    └── ses-01
        └── anat
```
however, the **session ** folder is not indispensable to BIDS. We can make it more simple, like follows:  

```
HCP_ALL_family/
└── sub-100206
    └── func
    └── anat
```

>  subject
Structure: `sub-<participant label>`

One folder per subject in this dataset. Labels should be unique for each subject.

the BIDS sets different types of data. Must be one of:  

* 'func', 'dwi', 'fmap', 'anat', 'meg', 'eeg', 'ieeg', 'beh', 'pet'

The name for the datatype depends on the recording modality. We just use the modality inculding **func** and **anat** .

Except the defination of the folder hierarchy, the name of each file should be named by organized. Here is an example:  

```
├── anat
│   ├── sub-100206_from-MNI152NLin2009cAsym_to-T1w_mode-image_xfm.h5
│   └── sub-100206_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5
└── func
    ├── sub-100206_task-REST1_acq-LR_desc-confounds_timeseries.json
    ├── sub-100206_task-REST1_acq-LR_desc-confounds_timeseries.tsv
    ├── sub-100206_task-REST1_acq-LR_space-fsLR_den-91k_bold.dtseries.json
    ├── sub-100206_task-REST1_acq-LR_space-fsLR_den-91k_bold.dtseries.nii
    ├── sub-100206_task-REST1_acq-LR_space-fsLR_den-91k_bold.json
    ├── sub-100206_task-REST1_acq-LR_space-MNI152NLin2009cAsym_boldref.nii.gz
    ├── sub-100206_task-REST1_acq-LR_space-MNI152NLin2009cAsym_desc-brain_mask.nii.gz
    ├── sub-100206_task-REST1_acq-LR_space-MNI152NLin2009cAsym_desc-preproc_bold.json
    ├── sub-100206_task-REST1_acq-LR_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz
    ├── sub-100206_task-REST1_acq-RL_desc-confounds_timeseries.json
    ├── sub-100206_task-REST1_acq-RL_desc-confounds_timeseries.tsv
    ├── sub-100206_task-REST1_acq-RL_space-fsLR_den-91k_bold.dtseries.json
    ├── sub-100206_task-REST1_acq-RL_space-fsLR_den-91k_bold.dtseries.nii
    ├── sub-100206_task-REST1_acq-RL_space-fsLR_den-91k_bold.json
    ├── sub-100206_task-REST1_acq-RL_space-MNI152NLin2009cAsym_boldref.nii.gz
    ├── sub-100206_task-REST1_acq-RL_space-MNI152NLin2009cAsym_desc-brain_mask.nii.gz
    ├── sub-100206_task-REST1_acq-RL_space-MNI152NLin2009cAsym_desc-preproc_bold.json
    └── sub-100206_task-REST1_acq-RL_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz
```

we need to noticed that the file name of func data should contains follow properties:

_**subjects:** sub-*_

_**task:** task-*_

_**acquire(the phase encode direction):** acq-*_

_**space:** space-*_

_**status:** desc-preproc_

_**modality:** bold.nii.gz_

>  those properties were concatenate by "_"

the anat file name should contains follow properties:  
  
_**subjects:** sub-*_  

_**transinfo:** from-MNI152NLin2009cAsym_to-T1w_  

_**mode:** image_  

_**file type:** xfm.h5_  

so ,we can see the structure of BIDS is quite different from the HCP dataset. We need to write a script to convert HCP dataset into BIDS. However, if we want use the XCP-ABCD to process the fMRI data directly, we will need to do some preparatory works but not just convert exist HCP dataset into BIDS. Besides the BIDS structure, we should have confounds file for regression step in XCP-ABCD. However, HCP only provide motion file, we need to calculate cerebrospinal fluid (CSF) and white matter (WM) signals from bold file for each subject. The thing has been mentioned in Step 1. Here, I use the wmparc.2.nii.gz file to extract the signal of Whiter matter and CSF for each subject.


```
clear;clc;
% set the root path
root_path = '/HCP_data_dir/Resting_State_fMR1_2_Preprocessed';
code_path = '/HCP_data_dir/HCP_data/code/';
% set mask 
wm_mask = '/HCP_data_dir/code/WM_csf_mask/final_csf_10_mask.nii.gz';
csf_mask = '/HCP_data_dir/code/WM_csf_mask/final_WM_10_mask.nii.gz';
whole_brain = '/HCP_data_dir/code/WM_csf_mask/brainmask_fs.2.nii.gz';
% set list 

%fid = fopen([root_path,filesep,'code/data_name.txt'],'r');
%data_name = textscan(fid,'%d%d');
%fclose(fid)
data_name = GetFiles(root_path);

MyPar = parpool('local',8);
parfor i = 1:length(data_name)
    %get the LR and RL data
    data_type = GetFiles([root_path,filesep,num2str(data_name{i}),filesep,'MNINonLinear/Results/']);
    data_nii_LR = [root_path,filesep,num2str(data_name{i}),filesep,'MNINonLinear/Results/',data_type{1},filesep,data_type{1},'.nii.gz'];
    data_nii_RL = [root_path,filesep,num2str(data_name{i}),filesep,'MNINonLinear/Results/',data_type{2},filesep,data_type{2},'.nii.gz'];
    %get file dir
    [path_LR,~,~] = fileparts(data_nii_LR);
    [path_RL,~,~] = fileparts(data_nii_RL);
    if exist(data_nii_LR,'file') && exist(data_nii_RL,'file')
    % extract signal from wm_signal by using FSL: fslmeants
        if exist([path_LR,filesep,'wm_mean_signal.txt'],'file') && exist([path_LR,filesep,'csf_mean_signal.txt'],'file')  && exist([path_LR,filesep,'whole_mean_signal.txt'],'file')
            continue
        else
            cmd = ['fslmeants -i ',data_nii_LR,' -o ',path_LR,filesep,'wm_mean_signal.txt',' -m ', wm_mask];
            system(cmd);
            disp([num2str(data_name{i}),data_type{1},'WM already done']);
            cmd = ['fslmeants -i ',data_nii_RL,' -o ',path_RL,filesep,'wm_mean_signal.txt',' -m ', wm_mask];
            system(cmd);
            disp([num2str(data_name{i}),data_type{2},'WM already done']);
            % extract signal from csf_signal
            cmd = ['fslmeants -i ',data_nii_LR,' -o ',path_LR,filesep,'csf_mean_signal.txt',' -m ', csf_mask];
            system(cmd);
            disp([num2str(data_name{i}),data_type{1},'csf already done']);
            cmd = ['fslmeants -i ',data_nii_RL,' -o ',path_RL,filesep,'csf_mean_signal.txt',' -m ', csf_mask];
            system(cmd);
            disp([num2str(data_name{i}),data_type{2},'csf already done']);
            % extract signal from whole_brain_signal
            cmd = ['fslmeants -i ',data_nii_LR,' -o ',path_LR,filesep,'whole_mean_signal.txt',' -m ', whole_brain];
            system(cmd);
            disp([num2str(data_name{i}),data_type{1},'whole already done']);
            cmd = ['fslmeants -i ',data_nii_RL,' -o ',path_RL,filesep,'whole_mean_signal.txt',' -m ', whole_brain];
            system(cmd);
            disp([num2str(data_name{i}),data_type{2},'whole already done']);
        end
    else
        out_sub{i} = num2str(data_name{i});
    end  
end   
out_sub(cellfun(@isempty,out_sub))=[];
out_sub = cell2table(out_sub');
writetable(out_sub,[code_path,'RSF2_out.txt'],'Delimiter',' ');
delete(MyPar)
```



