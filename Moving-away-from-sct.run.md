Most file OS commands can be found [here (shutils)](https://docs.python.org/2/library/shutil.html) and [here (os)](https://docs.python.org/2/library/os.html)

# Basic sytem call replacement:
* Copy a file: `cp filename path` --> `shutil.copy(filename, path)`
* Delete a file: `rm path_to_file` --> `os.remove(path_to_file, ignore_errors=True)`
* Delete a folder (only) recursively: `rm -rf path` --> `shutil.rmtree(path, ignore_errors=True)`
* Get environment variable: `status, path_sct = commands.getstatusoutput('echo $SCT_DIR')` --> `path_sct = os.environ.get('SCT_DIR')`
* Rename a file: `mv filename1 filename2`--> `os.rename(filename1, filename2)`

# Calling another SCT function

Please DO NOT use sct.run('sct_xxx'). Instead, use:

~~~
sct_register_multimodal.main(args=['-i', 'template2anat.nii.gz',
                                   '-d', t2star_fname ,
                                   '-iseg', './label/template/PAM50_levels.nii.gz'
                                   '-dseg', t2star_sc_seg_fname,
                                   '-param', 'step=1,type=seg,algo=syn,metric=MeanSquares,iter=5:step=2,type=im,algo=slicereg,metric=MeanSquares,iter=5'])

sct_concat_transfo.main(args=['-w', 'warp_template2anat.nii.gz,{0}'.format(multimodal_warp_name),
                              '-d', t2star_fname,
                              '-o', total_warp_name])

~~~
N.B. Each element of the above list MUST be a string.