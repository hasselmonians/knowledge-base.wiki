# DeepLabCut

[DeepLabCut (DLC)](http://www.mousemotorlab.org/deeplabcut) is software written in Python that is designed to track animal movements from videos. It uses machine learning algorithms (using TensorFlow) to process the video and make high-definition predictions.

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
module load anaconda3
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
module load anaconda3
module load cuda/10.0
python -m deeplabcut
```

### Known issues

* DeepLabCut gets grumpy if it can't load a GUI.
Maybe better to run it exclusively through SCC-OnDemand.


<!-- > The GUI does not work on the cluster. The cluster should be used for performing training and using trained models, not for manual sorting using the GUI.

You can use DLC on the shared computing cluster (SCC) by [logging in](https://www.bu.edu/tech/support/research/system-usage/using-scc/access-security/) and using the following shell commands.

```bash
$ qrsh -l gpus=1 -l gpu_c=3.5
$ module load anaconda
$ module load tensorflow/1.13.1
$ conda activate /projectnb/hasselmogrp/deeplabcut
```
Then you can run your python script normally (e.g. `import deeplabcut as dlc` etc.)

Make sure to have a `~/.condarc` file that contains:

```
####
        envs_dirs:
        - /projectnb/hasselmogrp/your_loginname/.conda/envs
        - ~/.conda/envs
        pkgs_dirs:
        - /projectnb/hasselmogrp/your_loginname/.conda/pkgs
        - ~/.conda/pkgs
        env_prompt: ({name})

####
```

If you need to make modifications to your `conda` environment, you should copy the DeepLabCut environment
to your own directory, and then make the edits you need.

```bash
$ cp -r /projectnb/hasselmogrp/deeplabcut /projectnb/hasselmogrp/YOUR_DIRECTORY
``` -->
