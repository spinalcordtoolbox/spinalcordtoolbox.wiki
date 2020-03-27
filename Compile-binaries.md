SCT is shipped with pre-compiled binaries. This page explains where these binaries come from and how they are compiled.

## isct_ants*

The following binaries come from the [ANTs](http://stnava.github.io/ANTs/) project:

- isct_antsApplyTransforms
- isct_antsRegistration
- isct_antsSliceRegularizedRegistration
- isct_ComposeMultiTransform

They were compiled according following the procedure described below, and then renamed to add the `isct_` suffix.

## isct_propseg

This binary was compiled using the source code available under `dev/isct_propseg`.

## isct_dice_coefficient

This binary was compiled using the source code available under `dev/isct_dice_coefficient`.

## isct_check_detection

This binary was compiled using the source code available under ???

## isct_spine_detect, isct_train_svm

These binaries were compiled by a collaborator (M. Sdika) and are available at https://www.creatis.insa-lyon.fr/site7/en/ctrDetect. The source code is currently not available, but will be at some point. If we need to re-compile the source, we can contact M. Sdika. 

