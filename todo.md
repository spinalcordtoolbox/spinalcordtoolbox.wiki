# TODO

** PLEASE NOW USE THIS LINK: **
https://www.nitrc.org/pm/task.php?group_id=831&group_project_id=1521

In order of priority:

* Package creation
    * do not copy the testing folder in /usr/local and make it clear how to use it.
    * check library existence: check for bash_profile extensively, delete log file at the beginning and add date after "#SPINALCORDTOOLBOX"
* installer
    * do not run sct_check_existence... because bad interaction with sudo
    * check for NeuroDebian-style installation of FSL -> http://lcni.uoregon.edu/mediawiki/index.php/.bash_profile
    * replace "source .bash_profile" by ". .bash_profile"
* **INST: automatic update / installation of patches**. If users finds a bug, we fix it and update the version: X.X.+1. Then we give the user a patch that:
    * compare his version and the latest version
    * download the appropriate patches (curl or wget)
    * replace his current files (use sudo and chmod 775)
    * update his version.txt file
* sct_check_existence
    * deal with non-OSX OS for bash_profile (cshrc) and c3d installation
* ADD RESULTS IN TESTING FOR CHECKING INTEGRITY
* fix uncomplete segmentation problem on sct_straighten_spinalcord
* change create_package.py for Debian (remove Apple double files)
* for WarpMultiTransform, create a function to replace NN interpolation with trilinear + thresholding.
* use segmentation to register template with anat
* find another location of naming for sct_utils, sct_numbs...
* improve registration to template. More details [here](reg_to_template)
* try `antsMotionCorr` for motion correction of DWI data. Example here: http://stnava.github.io/fMRIANTs/
* develop a method to compute cross-sectional areas on a binary image, following the spinal cord curvature (must take partial volume into account). This module would provide CSAs based on the template registration (comparison with PropSeg results).
* add denoising: https://github.com/nipy/dipy/blob/master/dipy/denoise/denspeed.pyx
* Display probabilistic nerve root location on the template as perpendicular planes on the template.
* Segmentation GM using initialization from AMU template. Two possible methods: (i) Using active shape model (Benjamin), (ii) Use ANTS (label fusion)
* dmri and fmri slicewise moco with regularization along z and t (spline)
* disco (revgrad) in python

Good practice:

* create temp folder based on date and time and put everything in there. E.g.: tmp.201404101823 --> see example in `sct_dmri_separate_b0_and_dwi.py`
* Use environment variable for where the toolbox is, e.g. SCT_DIR (however, bug in my station)

PropSeg (and relatives):

* fix the spinal cord detection module problem -> gap?
* add -init option to sct_detect_spinalcord
* add -init option to PropSeg when using centerline input
* fix the random error (probably due to optimizer's initialization...)
* improve stability
* add regularization on surface deformation (minimization of the first derivative)
* fix the documentation about dimensions on binaries
* comment and rearrange the code (particularly the propagation module)
	- input: one or two directions of propagation
	- input: one point instead of three points
	- input: more parameter settings in the input
* find cool correlation between spinal cord areas (or UCCA) and anatomical parameters

ITK/VTK in Python

* How to call ITK from Python?
* utilisation de Cython?
* Strategy to distribute libraries --> include all?
* how to find library dependencies?
* how to distribute a series of program to users: standalone? as a big toolbox? 
* strategy for installation file
