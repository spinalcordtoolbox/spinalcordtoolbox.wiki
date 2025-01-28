# Installing for GPU inference

This page describes how to install SCT to use GPU inference using CUDA on Linux. This page is based on [this GitHub comment](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/4421#issue-2225637456).

Please note that GPU support is currently an internal feature recommended only to experienced users. The feature was added in v6.3 by PR [#4421](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/4421).

Table of Contents:

1. [Cloning SCT](#step-1-cloning-the-sct-repository)
2. [Installing SCT](#step-2-installing-sct-for-gpu)
3. [Verify that SCT can access the GPUs](#step-3-verify-that-sct-can-access-the-gpus)
4. [Run GPU inference](#step-4-run-gpu-inference)

## Step 1: Cloning the SCT repository

Clone the SCT repository using the following command:

```bash
git clone git@github.com:spinalcordtoolbox/spinalcordtoolbox.git
```

## Step 2: Installing SCT for GPU

Then, install SCT using the `-g` flag to install GPU version of PyTorch:

~~~bash
cd spinalcordtoolbox
./install_sct -iyg
~~~

## Step 3: Verify that SCT can access the GPUs

Run the following command to make sure that `sct_check_dependencies` displays all the available GPUs.

~~~bash
sct_check_dependencies
~~~

Expected output:

~~~bash
...
OPTIONAL DEPENDENCIES
---------------------
Check FSLeyes version...............................[OK] (1.10.1)
Check if CUDA is available in PyTorch...............[OK]
Check CUDA version used by PyTorch..................[OK] (12.1)
Check number of GPUs available to PyTorch...........[OK] (Device count: 4)      <-- notice the number of GPUs available
Testing PyTorch (torch.tensor multiplication).......[OK]
...
~~~

Note that the number of available GPUs can be different on your machine.

Now, set `CUDA_VISIBLE_DEVICES` to one of the GPU IDs and re-run `sct_check_dependencies` to make sure that the "number of GPUs available to PyTorch" drops to 1.

~~~bash
CUDA_VISIBLE_DEVICES=1 sct_check_dependencies
~~~

Expected output:

~~~bash
...
OPTIONAL DEPENDENCIES
---------------------
Check FSLeyes version...............................[OK] (1.10.1)
Check if CUDA is available in PyTorch...............[OK]
Check CUDA version used by PyTorch..................[OK] (12.1)
Check number of GPUs available to PyTorch...........[OK] (Device count: 1)      <-- notice that the number of GPUs available is now 1
Testing PyTorch (torch.tensor multiplication).......[OK]
...
~~~

## Step 4: Run GPU inference

To turn on the GPU inference, set `SCT_USE_GPU=1`, for example:

~~~bash
CUDA_VISIBLE_DEVICES=1 SCT_USE_GPU=1 sct_deepseg -i ${file}.nii.gz -task seg_sc_lesion_t2w_sci
~~~

> [!NOTE]  
> If you have multiple GPUs, you can select the one you want to use using the `CUDA_VISIBLE_DEVICES` variable. The numbering starts from `0`.

> [!NOTE]  
> Note that it is important that the command is a single line.

