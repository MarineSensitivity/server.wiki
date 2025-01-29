# Extend volume 120 to 200 GB (2024-01-29)

- Big queries run out of disk space.

# Extend volume 60 to 120 GB (2024-12-27)

## Modify volume

- [Extend or modify disk volume - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-operations-for-vmware-admins/disk-volume.html)

Extended from 60 GB to 120 GB.

## Extend volume

- [Extend the file system after resizing an Amazon EBS volume - Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html)

```bash
sudo lsblk
```

```
NAME     MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0      7:0    0 55.7M  1 loop /snap/core18/2829
loop1      7:1    0 63.7M  1 loop /snap/core20/2434
loop2      7:2    0 73.9M  1 loop /snap/core22/1722
loop4      7:4    0 55.4M  1 loop /snap/core18/2846
loop5      7:5    0 44.3M  1 loop /snap/snapd/23258
loop6      7:6    0   64M  1 loop /snap/core20/2379
loop7      7:7    0 73.9M  1 loop /snap/core22/1663
loop8      7:8    0   87M  1 loop /snap/lxd/29351
loop9      7:9    0 38.8M  1 loop /snap/snapd/21759
loop10     7:10   0 25.7M  1 loop /snap/amazon-ssm-agent/9565
loop12     7:12   0 26.3M  1 loop /snap/amazon-ssm-agent/9881
loop13     7:13   0 89.4M  1 loop /snap/lxd/31333
xvda     202:0    0   20G  0 disk 
├─xvda1  202:1    0 19.9G  0 part /
├─xvda14 202:14   0    4M  0 part 
└─xvda15 202:15   0  106M  0 part /boot/efi
xvdb     202:16   0   60G  0 disk /share
```

The Xen instance volume `xvdb` (for `/share`) has no partitions.

```bash
df -hT
```

```
Filesystem     Type   Size  Used Avail Use% Mounted on
/dev/xvdb      xfs     60G   60G  190M 100% /share
```

Grow:

```
sudo xfs_growfs -d /share
```

Confirm:

```bash
df -hT
```

```
Filesystem     Type   Size  Used Avail Use% Mounted on
/dev/xvdb      xfs    120G   61G   60G  51% /share
```

