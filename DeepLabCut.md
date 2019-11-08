# DeepLabCut

[DeepLabCut (DLC)](http://www.mousemotorlab.org/deeplabcut) is software written in Python that is designed to track animal movements from videos. It uses machine learning algorithms (using TensorFlow) to process the video and make high-definition predictions.

> The GUI does not work on the cluster. The cluster should be used for performing training and using trained models, not for manual sorting using the GUI.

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
```
