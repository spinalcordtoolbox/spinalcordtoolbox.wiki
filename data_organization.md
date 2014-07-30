# Data organization

Please respect the following path/file naming:

- subject_x/
    - t1/
        - t1.nii.gz
    - t2/
        - t2.nii.gz
    - dmri/
        - dmri.nii.gz
        - bvecs.txt
        - bvals.txt
    - mt/
        - mt0.nii.gz
        - mt1.nii.gz
        - mtr.nii.gz

An example batch to process multi-parametric data can be found [here](    [batch_process.sh](https://github.com/neuropoly/spinalcordtoolbox/blob/master/batch_processing.sh)
)