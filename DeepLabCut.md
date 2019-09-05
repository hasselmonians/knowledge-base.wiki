# DeepLabCut

[DeepLabCut (DLC)](http://www.mousemotorlab.org/deeplabcut) is software written in Python that is designed to track animal movements from videos. It uses machine learning algorithms (using TensorFlow) to process the video and make high-definition predictions.

> The GUI does not work on the cluster. The cluster should be used for performing training and using trained models, not for manual sorting using the GUI.

You can use DLC on the shared computing cluster (SCC) by [logging in](https://www.bu.edu/tech/support/research/system-usage/using-scc/access-security/) and using the following shell commands.

```bash
$ qrsh -l gpus=0.25 -l gpu_c=3.5 -pe omp 4
$ scc-centos7
$ module load python3/3.6.5
$ module load tensorflow/r1.12
$ module load cuda/9.0
$ pip install --user wxPython
$ pip install --user deeplabcut
```

Then you can run your python script normally (e.g. `import deeplabcut as dlc` etc.)

You can ignore all ALSA warnings/errors. They refer to sound drivers not installed on the SCC. You should also be able to use Anaconda to install if you prefer (not recommended by SCC technical staff). If `TensorFlow r1.12` doesn't work, you can also install older versions with the `--user` flag.

### Using Anaconda

If you want to use conda to manage your installation:

```bash
$ module load anaconda3
```

Make sure to have a `~/.condarc` file that contains:

```
####
envs_dirs:
        - /projectnb/hasselmogrp/username/.conda/envs
pkgs_dirs:
        - /projectnb/hasselmogrp/username/.conda/pkgs
####
```