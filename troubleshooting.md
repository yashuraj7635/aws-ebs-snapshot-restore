# 🛠️ Troubleshooting Guide

This document contains all the issues encountered during the implementation of the AWS EBS Snapshot Restore project and how they were resolved.

---

# Issue 1: Device Name Confusion

## Problem

While attaching the restored EBS volume, I expected to use `/dev/xvdf`, but AWS Console displayed `/dev/sdf`.



## Cause

AWS internally maps Linux device names.

For example,

```
AWS Console
/dev/sdf
```

becomes

```
Linux
/dev/xvdf
```

## Solution

Attached the volume using `/dev/sdf` and verified the actual device name using:

```bash
lsblk
```

---

# Issue 2: Unable to Mount the Restored Volume

## Command

```bash
sudo mount /dev/xvdf1 /restore
```

## Error

```
mount: /restore: wrong fs type,
bad option,
bad superblock on /dev/xvdf1,
missing codepage or helper program,
or other error.
```



## Investigation

Checked storage information using:

```bash
lsblk

lsblk -f

sudo fdisk -l

sudo blkid

sudo file -s /dev/xvdf

sudo file -s /dev/xvdf1
```

---

# Issue 3: Filesystem Analysis

The filesystem inspection showed

```
/dev/xvdf1
TYPE="xfs"
```

Both the original root volume and restored volume had the same filesystem UUID.

This happened because the restored volume was created from a snapshot of the root disk.


---

# Issue 4: Duplicate XFS UUID

## Root Cause

Linux does not allow mounting two XFS filesystems with identical UUIDs simultaneously.

Since the restored volume was an exact copy of the original root volume, both had identical UUIDs.

---

# Resolution

Mounted the filesystem using the `nouuid` option.

```bash
sudo mount -o nouuid /dev/xvdf1 /restore
```



---

# Issue 5: Data Verification

After mounting successfully, verified the restored data.

```bash
ls /restore

ls /restore/home/ec2-user/EBS_project

cat /restore/home/ec2-user/EBS_project/project.txt
```

Output

```
hello yash how are you doing Today, this is your 1st EBS project
```



---

# Lessons Learned

During this project I learned:

- Amazon EBS Snapshot creation
- Amazon EBS restore process
- Linux disk management
- Difference between disks and partitions
- Filesystem inspection
- XFS duplicate UUID issue
- Linux mount troubleshooting
- Disaster Recovery on AWS
- AWS resource cleanup best practices