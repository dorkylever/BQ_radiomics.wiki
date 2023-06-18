The following parameters are used in the configuration file to specify various settings and options for the program:

***

* target_dirDescription: This parameter specifies the target folder that contains the input data for sphere creation.
      Value: 'E:\220204_BQ_dataset\scans_for_sphere_creation\'
* labs_of_int
Description: This parameter defines the labels of interest. If there are multiple contours, specify the desired labels separated by commas. Otherwise, leave it as a single label.
Value: '1'
* norm_methods
Description: This parameter determines the normalization method to be used.
Value: 'subtraction'
* norm_label
Description: This parameter specifies whether normalization should be applied to the labels as well.
Value: true
* ref_vol_path
Description: This parameter sets the path to the reference volume used for sphere creation.
Value: 'E:\220204_BQ_dataset\scans_for_sphere_creation\radiomics_output\rigids\200721_MPTLVo3_CT_4T1_Ms_D7_C1_002.nrrd'
* stage_dir
Description: This parameter defines the directory name for stage labels.
Value: 'my_stage_labels'
* scan_dir
Description: This parameter specifies the directory name for input images.
Value: 'my_imgs'
* tumour_dir
Description: This parameter sets the directory name for the sphere with a radius of 15 units.
Value: 'my_sphere_15'
Please note that the values provided above are example values and should be replaced with the actual values and paths relevant to your specific use case.