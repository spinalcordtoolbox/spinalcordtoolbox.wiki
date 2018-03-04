The dev/ folder contains a lot of junk and a lot of still-in-use functions. The purpose of this wiki page is to give an up-to-date overview:

**Still in use**
- atlas --> WM atlas creation
- spinal_level

**Code to be compile (so we should probably move somewhere else)**
- isct_bsplineapproximator --> Not used
- isct_crop_image --> Ben: I think this has been replaced by Python code
- isct_dice_coefficient --> Ben: still used to compile the binary, but I implemented the Python code
- isct_orientation3d --> Still used
- isct_propseg --> Still used
- isct_vesselness --> Not used

**Could be used in the future**
- githook
- GM_atlas
- itk_transfo
- sct_correct_header_mosaic.sh
- sct_nin_convert_dcm2nii.py

**Not used**
- Batch_moco_not_fully_functionnal.m
- moco_elastic
- morphomath
- oc_seg
- pipeline.key
- sct_apply_local_filter.py
- sct_average_multiecho.sh
- sct_dmri_moco__old.py
- sct_get_centerline
- sct_icv.py
- sct_register_graymatter
- sct_resample
- sct_scad.py
- sct_schedule_TxTy.txt
- sct_segment_gray_matter_asman
- sct_smooth_spinal_cord__ISABELLE.py
- sct_smooth_spinal_cord_shifting_centerline.py
- tamag
- wt_scripts

**Dunno**
- control_points --> Old code that was used to create the NURBS. Not used anymore.
- denoise --> Two denoising methods (non local means). Not sure if they are used.
- generate_ml_data.py --> Charley: Not longer used
- optVesselNessFilter.py --> Not used
- sct_change_nifti_pixel_type --> Not used, as integrated in sct_image
- sct_detect_spinalcord --> Old code that was part of PropSeg. Not used.
- sct_hausdorff_distance --> Replaced by sct_compute_hausdorff_distance. Not used.
- sct_machine_learning.py --> Not used
- sct_modif_header --> Not used
- sct_nurbs.py --> Not used
- sct_register_spine_straightened_to_template.py --> Not used
- sct_register_straight_spinalcord_to_template.py --> Not used
- sct_sdika_3.py --> Charley: Not longer used
- sct_sdika.py --> Charley: Not longer used
- sct_seg_utility.py --> Not used, but do we have this tool? It crops the image around the centerline, slice by slice.
- sct_transform_VTK_mesh --> Not used
- straightening --> Not used
- template --> Not used
- template_creation --> Replaced by https://github.com/neuropoly/template/
- template_preprocessing --> Replaced by https://github.com/neuropoly/template/
- viewer_slider --> Not used
