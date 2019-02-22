# Connect to the SCC
You can use the secure shell protocol (SSH) to connect to the shared computing cluster and remote file storage. 

## Linux & MacOS

Use the terminal. Type:

```bash
ssh username@scc1.bu.edu
```

You can enable X-forwarding with the `-X` option on Linux-based machines or the `-Y` option on MacOS

```bash
ssh -X username@scc1.bu.edu
```

## Windows

You will need [MobaXterm](https://www.bu.edu/tech/support/research/system-usage/getting-started/connect-ssh/) or some other software.

# Transfer files to/from the SCC

## Linux

On GNU/Linux machines, you should use the secure file transfer protocol. From the local machine:

```bash
# transfer from local to remote
scp /path/to/origin/on/local username@scc1.bu.edu:/path/to/destination
# transfer from remote to local
scp username@scc1.bu.edu:/path/to/origin/on/remote /path/to/destination/on/local
```

You can also mount the cluster directly to your file system. To mount `/projectnb/hasselmogrp` at `/mnt/hasselmogrp`, first create the location and then mount the cluster.

```bash
# create the location (only must be done once)
sudo mkdir /mnt/hasselmogrp
# mount the cluster
sudo sshfs username@scc1.bu.edu:/projectnb/hasselmogrp /mnt/hasselmogrp -o allow_other
```
You will need both your super user password and your BU/Kerberos password. It will stay mounted until you unmount or shut down.

## MacOS

You can use the `scp` method as noted above, but can also use [Fetch[(https://www.bu.edu/tech/support/research/system-usage/getting-started/get-started-file-transfer/) which is provided by BU.

## Windows

The easiest method is to use [MobaXterm](https://www.bu.edu/tech/support/research/system-usage/getting-started/get-started-file-transfer/) which is provided by BU.