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
  
we can use the wmparc.2.nii.gz file to extract the signal of Whiter matter and CSF for each subject , and save them in txt file for future process.

Now, we have a sample understanding about HCP-style image and the structure of the storage of HCP datasets. Next, we will move on what is BIDS protocal and how to prepare files for post-denoise.

# Step2: Convert the HCP style dataset into the BIDS structure

Considering for the standard process of fMRI data, we use the fMRIPrep and XCP-ABCD tools to process the fMRI data of HCP. However, we need convert the HCP style dataset into the BIDS structure becasue of the input restriction of XCP-ABCD. That is the reason why we look through the HCP style datasets firstly. The BIDS standard structure aims to organise and describe neuroimaging data in a uniform way to simplify data sharing through the scientific community. Let's look at the BIDS structure first and next to convert the HCP Young Adult dataset into BIDS structure.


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
└── sub-01
    └── func
    └── anat
```

>  subject
Structure: `sub-<participant label>`

One folder per subject in this dataset. Labels should be unique for each subject.

the BIDS sets different types of data. Must be one of:  

* 'func', 'dwi', 'fmap', 'anat', 'meg', 'eeg', 'ieeg', 'beh', 'pet'

The name for the datatype depends on the recording modality.

# BIDS folder example 
Below is the folder hierarchy for one of the [BIDS example datasets](https://github.com/INCF/BIDS-examples).
It has multiple subjects of data, and includes metadata files (`.tsv` and `.json`) both between- and within-subjects.

Note that it has one session per subject, so this level is omitted.

```
ds001
├── dataset_description.json
├── participants.tsv
├── sub-01
│   ├── anat
│   │   ├── sub-01_inplaneT2.nii.gz
│   │   └── sub-01_T1w.nii.gz
│   └── func
│       ├── sub-01_task-balloonanalogrisktask_run-01_bold.nii.gz
│       ├── sub-01_task-balloonanalogrisktask_run-01_events.tsv
│       ├── sub-01_task-balloonanalogrisktask_run-02_bold.nii.gz
│       ├── sub-01_task-balloonanalogrisktask_run-02_events.tsv
│       ├── sub-01_task-balloonanalogrisktask_run-03_bold.nii.gz
│       └── sub-01_task-balloonanalogrisktask_run-03_events.tsv
├── sub-02
│   ├── anat
│   │   ├── sub-02_inplaneT2.nii.gz
│   │   └── sub-02_T1w.nii.gz
│   └── func
│       ├── sub-02_task-balloonanalogrisktask_run-01_bold.nii.gz
│       ├── sub-02_task-balloonanalogrisktask_run-01_events.tsv
│       ├── sub-02_task-balloonanalogrisktask_run-02_bold.nii.gz
│       ├── sub-02_task-balloonanalogrisktask_run-02_events.tsv
│       ├── sub-02_task-balloonanalogrisktask_run-03_bold.nii.gz
│       └── sub-02_task-balloonanalogrisktask_run-03_events.tsv
...
...
└── task-balloonanalogrisktask_bold.json
```

# Creating a BIDS folder hierarchy
Next we'll step through a sample process one might follow when creating a BIDS hierarchy for a new dataset.

## Create the folder hierarchy and top-level metadata file
First we'll create the folder hierarchy to be used in this format.

* Create the top-level project folder (`myProject/`)
* Create a top-level metadata files (`myProject/participants.tsv` and `myProject/task-mytask.json`)

## Create a subject's folder
Next we'll add the folder hierarchy for one subject:
* Create the `<Project>/<Subject>/<Session>/` folder (`myProject/sub-01/ses-01/`)

## Populate the datatype folder

Next we'll populate the first subject's folder with datatype folders. We'll have one
per data modality. We'll include a number of different modalities to describe
their associated metadata below, though most likely you won't have all of these for a
single subject (if you do, please make sure to open-source your data ;-) ).

**NOTE** all `run-` and `echo-` labels must only contain integers

Here's a list of these folders:

* **anat**: Anatomical MRI data (`myProject/sub-01/ses-01/anat/`)
   * Data:  
      * `sub-<>_ses-<>_T1w.nii.gz`
   * Metadata:
      * `sub-<>_ses-<>_T1w.json`
* **fmri**: Functional MRI data (`myProject/sub-01/ses-01/func/`)
   * Data:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_bold.nii.gz`
   * Metadata:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_bold.json`
   * Events:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_events.tsv`
* **fmap**: Fieldmap MRI data (`myProject/sub-01/ses-01/fmap/`)
   * Data:
      * `sub-<>_ses-<>_acq-<>_run-<>_phasediff.nii.gz`
      * `sub-<>_ses-<>_acq-<>_run-<>_magnitude1.nii.gz`
   * Metadata:
      * `sub-<>_ses-<>_acq-<>_run-<>_phasediff.json`
* **meg**: MEG data (`myProject/sub-01/ses-01/meg/`)
   * Data:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_proc-<>_meg.extension`
   * Metadata:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_proc-<>_meg.json`
   * Channel information:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<> _proc-<>_channels.tsv`
   * Events:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<> _proc-<>_events.tsv`
   * Sensor positions:
      * `sub-<>_ses-<>_acq-<>_photo.jpg`
      * `sub-<>_ses-<>_acq-<>_fid.json`
      * `sub-<>_ses-<>_acq-<>_fidinfo.txt`
      * `sub-<>_ses-<>_acq-<>_headshape.extension`
* **ieeg**: intracranial EEG data (`myProject/sub-01/ses-01/ieeg/`)
   * Data:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_ieeg.extension`
   * Metadata:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_ieeg.json`
   * Channel information:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_channels.tsv`
   * Events:
      * `sub-<>_ses-<>_task-<>_acq-<>_run-<>_events.tsv`
   * Electrode locations:
      * `sub-<>_ses-<>_acq-<>_electrodes.tsv`         _electrode xyz coordinates_
      * `sub-<>_ses-<>_acq-<>_coordsystem.json`        _coordinate metadata_      
      * `sub-<>_ses-<>_acq-<>_photo.jpg`              _operative photo_
* **dwi**: Diffusion Imaging Data (`myProject/sub-01/ses-01/dwi/`)
   * Data:  
      * `sub-< >_ses-< >_acq-< >_run-< >_dwi.nii.gz`
      * `sub-< >_ses-< >_acq-< >_run-< >_dwi.bval`
      * `sub-< >_ses-< >_acq-< >_run-< >_dwi.bvec`
   * Metadata:
      * `sub-< >_ses-< >_acq-< >_run-< >_dwi.json`
* **pet** Positron Emission Tomography Data (`myProject/sub-01/pet/`)
   * Data:
     * `sub-< >_ses-< >_pet.json`
     * `sub-< >_ses-< >_pet.nii.gz`
     * `sub-< >_ses-< >_recording-< >_blood.json`
     * `sub-< >_ses-< >_recording-< >_blood.tsv`

# BIDS: source, rawdata, derivatives

## BIDS Derivatives

Derivatives are outputs of (pre-)processing pipelines, capturing data and meta-data sufficient for a researcher to understand and (critically) reuse those outputs in subsequent processing. Standardizing derivatives is motivated by use cases where formalized machine-readable access to processed data enables higher level processing.

A derivative dataset is a collection of derivatives, or files that have been generated from the data. Broadly, a derivative can be considered to be preprocessed or processed, such that the data type is unchanged or changed, respectively, from that of the source data file(s).

BIDS Derivatives was finalized in version 1.4.0 of the BIDS specification.

### Tour of a BIDS Derivative

As with BIDS datasets, all conformant derivative datasets contain a `dataset_description.json`. New fields include `DatasetType`, which distinguishes `"derivative"` datasets from `"raw"`; `GeneratedBy`, a list of processes that generated the data; `SourceDatasets`, a list of datasets used to generate the derivative.

```YAML
{
  "Name": "FMRIPREP Outputs",
  "BIDSVersion": "1.4.0",
  "DatasetType": "derivative",
  "GeneratedBy": [
    {
      "Name": "fmriprep",
      "Version": "1.4.1",
      "Container": {
        "Type": "docker",
        "Tag": "poldracklab/fmriprep:1.4.1"
        }
    },
    {
      "Name": "Manual",
      "Description": "Re-added RepetitionTime metadata to bold.json files"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "10.18112/openneuro.ds000114.v1.0.1",
      "URL": "https://openneuro.org/datasets/ds000114/versions/1.0.1",
      "Version": "1.0.1"
    }
  ]
}
```

#### Preprocessed data

Data is considered to be *preprocessed* if it is fundamentally similar to the source data. Artifact removal, motion correction and resampling to a template space are examples of preprocessing.

An example of a subject with simultaneous EEG/fMRI resting state scan, aligned along with a T1w image to the MNI305 template:

```
pipeline1/
  sub-01/
    anat/
      sub-01_space-MNI305_T1w.nii.gz
      sub-01_space-MNI305_T1w.json
    eeg/
      sub-01_task-rest_desc-filtered_eeg.edf
      sub-01_task-rest_desc-filtered_eeg.json
    func/
      sub-01_task-rest_space-MNI305_desc-preproc_bold.nii.gz
      sub-01_task-rest_space-MNI305_desc-preproc_bold.json
```

The `space` entity indicates that a file is aligned to some reference space. For standard templates, this is sufficient. For custom templates (e.g., individual or study-specific), additional `SpatialReference` metadata is required in the JSON sidecar files.

The `desc` (description) entity allows for unrestricted alphanumeric labels, in the absence of a more appropriate entity to distinguish one file from another.

#### Derivative data types
Data is considered to be *processed* if it is fundamentally different to the source data. Processed data may differ substantially in BIDS datatypes from the original input data.

The initial offering of BIDS Derivatives only specifies anatomical derivatives that are of general use: masks and segmentations.

Mask images are binary images with 1 representing the region of interest and all other voxels containing 0. The following example shows a manually constructed lesion mask:

```
manual_masks/
  sub-01/
    anat/
      sub-01_desc-lesion_mask.nii.gz
      sub-01_desc-lesion_mask.json
```

A mask of the functionally-defined area fusiform face area could be encoded:

```
localizer/
  sub-01/
    func/
      sub-01_task-loc_space-individual_label-FFA_mask.nii.gz
      sub-01_task-loc_space-individual_label-FFA_mask.json
```

BIDS Derivatives introduces "discrete segmentations" and "probabilisitic segmentations".

> A *segmentation* is a labeling of regions of an image such that each location (for example, a voxel or a surface vertex) is identified with a label or a combination of labels. Labeled regions may include anatomical structures (such as tissue class, Brodmann area or white matter tract), discontiguous, functionally-defined networks, tumors or lesions.
> 
> A *discrete segmentation* represents each region with a unique integer label. A *probabilistic segmentation* represents each region as values between 0 and 1 (inclusive) at each location in the image, and one volume/frame per structure may be concatenated in a single file.

A BIDS App that calculates ROIs in BOLD space from the automated anatomical labeling (AAL, doi:[10.1006/nimg.2001.0978]) could store discrete and probabilistic (or partial volume) segmentations as follows:

```
tissue_segmentation/
  desc-AAL_dseg.tsv
  desc-AAL_probseg.json
  sub-01/
    func/
      sub-01_task-rest_desc-AAL_dseg.nii.gz
      sub-01_task-rest_desc-AAL_probseg.nii.gz
```

The `dseg.tsv` file is a lookup table for interpreting a discrete segmentation and `probseg.json` contains a list identifying the labels for each consecutive volume.

#### Unspecified data types

Derivatives can never be fully specified, as new methods can always be developed, requiring new data representations. BIDS recognizes this and encourages adopting "BIDS-style naming conventions":

> Additional files and folders containing raw data MAY be added as needed for special cases. All non-standard file entities SHOULD conform to BIDS-style naming conventions, including alphabetic entities and suffixes and alphanumeric labels/indices. Non-standard suffixes SHOULD reflect the nature of the data, and existing entities SHOULD be used when appropriate.

This recommendation remains in force for derivatives datasets. Additionally, BIDS Derivatives acknowledges that it may be desirable to distribute derivatives generated by non-compliant applications, for the sake of reproducibility and non-duplication of effort. Therefore,

> if a BIDS dataset contains a `derivatives/` sub-directory, the contents of that directory may be a heterogeneous mix of BIDS Derivatives datasets and non-compliant derivatives.

One example of such a non-compliant derivative dataset would be FreeSurfer reconstructions of subject surfaces:

```
bids-root/
  derivatives/
    freesurfer/
      sub-01/
         label/
         mri/
         ...
      ...
  sub-01/
    anat/
      sub-01_T1w.nii.gz
  ...
```

Note that subject directory names conform to BIDS conventions, but contents are determined by the generating application, in this case, FreeSurfer.

### Organizing datasets and their derivatives

BIDS Derivatives datasets are intended to be interpretable and distributable with or without the datasets used to generate them. This is necessary for storage and bandwidth constraints, as well as to permit the distribution of derivatives when the source data are restricted.

This independence affords flexibility in the relative organization of datasets. The following examples show three ways to organize, relative to each other, a raw BIDS dataset, a preprocessed derivative dataset, and an analysis that uses both as inputs.

A collection of derivative datasets may be stored in the `derivatives/` subdirectory of a BIDS (or BIDS Derivatives) dataset:

```
my_dataset/
  derivatives/
    preprocessed/
    analysis/
  sub-01/
  ...
```

A BIDS Derivatives dataset may contain references to its input datasets in the `sourcedata/` subdirectory:

```
my_analysis/
  sourcedata/
    raw/
    preprocessed/
  sub-01/
  ...
```

Note that the `sourcedata/` and `derivatives/` subdirectories constitute dataset boundaries. Any contents of these directories may be validated independently, but their contents must not affect the interpretation of the nested or containing datasets.

Unnested datasets are also possible. For example:

```
my_study/
  raw_data/
    sub-01/
    ...
  derivatives/
    preprocessed/
    analysis/
```