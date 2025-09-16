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

This will install the necessary dependencies for running GPU inference for `ivadomed` and `nnunetv2`-based models. However, if you want to use GPU inference for the contrast agnostic model (i.e. MONAI models), you will need to install an additional dependency outside of the normal installation.

### Step 2b: Installing CuPy (Optional)

If you are using the newest version of SCT, you can skip this step.

If you are using an older version of SCT that relies on the MONAI-based version of the contrast agnostic model, follow this step. _(Note that CPU inference for the contrast agnostic model is relatively quick even without CuPy, so you may wish to skip this step anyway.)_

<details>

> 

MONAI requires that CuPy be installed, and CuPy has several packages depending on which version of CUDA is installed on your machine. 

To find out the version of CUDA you have, run the command `nvidia-smi` in your terminal:

```console
> nvidia-smi
+---------------------------------------------------------------------------------------+
| NVIDIA-SMI 535.216.01             Driver Version: 535.216.01   CUDA Version: 12.2
```

Depending on the value, you will want to install the corresponding CuPy package into your SCT environment:

- `CUDA Version 12.x`: Install [`cupy-cuda12x`](https://pypi.org/project/cupy-cuda12x/)
- `CUDA Version 11.x`: Install [`cupy-cuda11x`](https://pypi.org/project/cupy-cuda11x/)
- `CUDA Version 10.x/9.x`: Install the package [specific to your version](https://pypi.org/search/?q=cupy-cuda).

To install the extra package into the SCT environment, run:

```bash
./python/envs/venv_sct/bin/pip install cupy-cuda12x  # replace with the version for your system
```

</details>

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

