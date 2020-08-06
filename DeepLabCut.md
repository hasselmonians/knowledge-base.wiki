[DeepLabCut (DLC)](http://www.mousemotorlab.org/deeplabcut) is software written in Python that is designed to track animal movements from videos. It uses machine learning algorithms (using TensorFlow) to process the video and make high-definition predictions.

## Quickstart

You can use a pre-installed DeepLabCut environment to get started right away.

### 1. Connect to the SCC

#### Connecting to the SCC via [SCC-OnDemand](https://github.com/hasselmonians/knowledge-base/wiki/SCC-OnDemand).
Create an interactive desktop session with at least one GPU with compute 3.5 or greater.
To do this, go to `Interactive Apps > Desktop` from the drop-down menu on the top bar.
Then, configure the options to look like the image below.
You can adjust the number of hours you need and the number of CPU cores and GPUs.
The final command indicates that you want a GPU of high enough quality to run DeepLabCut.

![](gfx/scc-ondemand-desktop-session-gpu.png)

#### Connecting to the SCC via a terminal
Alternatively, you can connect to the SCC via the terminal using X-forwarding,
where `USERNAME` is your BU/Kerberos login name.
On MacOS, use `ssh -Y` instead.

```bash
ssh -X USERNAME@scc1.bu.edu
qrsh -l gpus=1 -l gpu_c=3.5
```
### 2. Load the correct modules
In the terminal inside the desktop session, type the following commands,
pressing `Enter` after each command.
Creating the `conda` environment for DeepLabCut will take a little while.

```bash
module load miniconda
conda create  --name DLC-GPU-DC --file /projectnb/hasselmogrp/ahoyland/DLC-GPU-DC-spec.txt
conda activate DLC-GPU-DC
python
```

> **NOTE:** You only have to `create` the environment the *first time*.
Every other time you use DeepLabCut after the first,
you can just `activate` the environment.
You still have to `module load miniconda` each time, however.

### 3. Import deeplabcut
In the Python prompt, type:

```python
import deeplabcut as dlc
```

Then wait for the package to import.

### 4. When the prompt appears again, type:

```python
dlc.launch_dlc()
```

## Installing locally

Follow the [instructions](https://github.com/DeepLabCut/DeepLabCut/blob/master/conda-environments/README.md)
from the developers.