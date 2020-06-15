# DeepLabCut

[DeepLabCut (DLC)](http://www.mousemotorlab.org/deeplabcut) is software written in Python that is designed to track animal movements from videos. It uses machine learning algorithms (using TensorFlow) to process the video and make high-definition predictions.

## Quickstart

You can use a pre-installed DeepLabCut environment to get started right away.

1. Connect to the SCC via [SCC-OnDemand](https://github.com/hasselmonians/knowledge-base/wiki/SCC-OnDemand).
Create an interactive desktop session with at least one GPU with compute 3.5 or greater.

![](gfx/scc-ondemand-desktop-session-gpu.png)

Alternatively, you can connect to the SCC via the terminal using X-forwarding,
where `USERNAME` is your BU/Kerberos login name.

```bash
ssh -X USERNAME@scc1.bu.edu
qrsh -l gpus=1 -l gpu_c=3.5
```

2. In the terminal inside the desktop session, type the following commands,
pressing `Enter` after each command.

```bash
module load miniconda
conda activate DLC-GPU-DC
python
```

3. In the Python prompt, type:

```python
import deeplabcut as dlc
```

Then wait for the package to import.

4. When the prompt appears again, type:

```python
dlc.launch_dlc()
```

## Installing locally

Follow the [instructions](https://github.com/DeepLabCut/DeepLabCut/blob/master/conda-environments/README.md)
from the developers.

## Installing DeepLabCut on the SCC

To use DeepLabCut on the cluster, you will need to instantiate a conda environment.

### Creating a DeepLabCut conda environment

This command will create a new conda environment called `dlc`
and install `Python 3.7` and `TensorFlow 1.13.1` with GPU support.

> This will take a *long time* to complete.

```bash
module load miniconda
conda create -n dlc python=3.7 tensorflow-gpu=1.13.1
```

Then, activate the environment and install `deeplabcut`.

> This will also take a *long time*.

```bash
source activate dlc
pip install deeplabcut
```

Lastly, install `wxpython`.

> This step is much easier if you are using Anaconda
to manage your Python environments, as we have done here,
since `wxpython` doesn't [install easily](https://wxpython.org/pages/downloads/index.html) on GNU/Linux otherwise.

```bash
conda install -c anaconda wxpython=4.0.4
```

### Copying the environment

You can create an explicit copy of the environment above
using the following command.
Note that this will likely only work for Centos operating systems
(and thus for any node on the SCC).

```bash
conda create --name dlc --file /projectnb/hasselmogrp/ahoyland/envs/dlc-spec-file.txt
```

## Using DeepLabCut on the SCC

To use `deeplabcut`, you need to be on a CUDA-enabled compute node.
To begin an interactive session:

```bash
qrsh -l gpus=1 gpu_c=3.5
module load miniconda
module load cuda/10.0
python -m deeplabcut
```
