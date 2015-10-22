When fixing an issue, please add your github username and issue number. Example:
~~~
    # smooth segmentation (jcohenadad, issue #613)
    sct.run('fslmaths segmentation.nii.gz -kernel sphere 3 -fmean segmentation.nii.gz')
~~~