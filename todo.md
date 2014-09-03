# TODO

PLEASE DO NOT USE THIS PAGE ANY MORE-- USE THE "GIT ISSUES" INSTEAD.

In order of priority:

* remove Apple double files
* for WarpMultiTransform, create a function to replace NN interpolation with trilinear + thresholding.
* improve registration to template. More details [here](reg_to_template)
* try `antsMotionCorr` for motion correction of DWI data. Example here: http://stnava.github.io/fMRIANTs/
* add denoising: https://github.com/nipy/dipy/blob/master/dipy/denoise/denspeed.pyx
* Segmentation GM using initialization from AMU template. Two possible methods: (i) Using active shape model (Benjamin), (ii) Use ANTS (label fusion)
* dmri and fmri slicewise moco with regularization along z and t (spline)
* find cool correlation between spinal cord areas (or UCCA) and anatomical parameters

PropSeg (and relatives):

* add -init option to sct_detect_spinalcord
* add -init option to PropSeg when using centerline input
* add regularization on surface deformation (minimization of the first derivative)
* fix the documentation about dimensions on binaries
* comment and rearrange the code (particularly the propagation module)
	- input: one or two directions of propagation
	- input: one point instead of three points
	- input: more parameter settings in the input
