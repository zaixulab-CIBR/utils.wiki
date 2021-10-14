# HCP style datasets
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
for file in `cat language_file_sub.txt`
do
  unzip -q -d /HCP_unzip_data_dir ${file}
  echo $file
done 
```
> you can write a for loop to unzip all modality file for each subjects or excute above script for each modality

this unzip step will take a long time to do and you can use GNU Parallel to speed it or screen to make it excute silencely.
for example,you can typo like follows to do it:
```
cd /HCP_ALL_family_process_dir/code/
screen 
sh unzip_fie.sh
```


