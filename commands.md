# 📜 Commands Used - AWS EBS Snapshot and Restore

This document contains all the Linux commands used during the implementation of the **AWS Project 8: Create EBS Snapshots and Restore an EC2 Instance**.

---

# Step 1: Create a Project Directory

## Command

```bash
mkdir EBS_project
```

## Why this command?

Creates a new directory named **EBS_project** to store the sample file that will later be backed up using an Amazon EBS Snapshot.

---

# Step 2: Move into the Project Directory

## Command

```bash
cd EBS_project
```

## Why this command?

Changes the current working directory to **EBS_project** so all project files are created inside it.

---

# Step 3: Create a Sample File

## Command

```bash
echo "hello yash how are you doing Today, this is your 1st EBS project" > project.txt
```

## Why this command?

Creates a sample text file named **project.txt**.

This file acts as the test data to verify that the restored EBS volume contains the same data after the snapshot restoration.

---

# Step 4: Verify File Contents

## Command

```bash
cat project.txt
```

## Why this command?

Displays the contents of **project.txt** to confirm that the sample data has been written successfully.

---

# Step 5: Check Current Directory

## Command

```bash
pwd
```

## Why this command?

Displays the current working directory.

This confirms that the sample file is stored inside the expected project directory.

---

# Step 6: Display Attached Block Devices

## Command

```bash
lsblk
```

## Why this command?

Lists all block storage devices attached to the EC2 instance.

This helps identify newly attached EBS volumes.

---

# Step 7: Display Filesystem Information

## Command

```bash
lsblk -f
```

## Why this command?

Displays block devices along with:

- Filesystem Type
- UUID
- Mount Points

Useful for identifying partitions and mounted filesystems.

---

# Step 8: Display Partition Information

## Command

```bash
sudo fdisk -l
```

## Why this command?

Displays detailed disk partition information.

Used to verify whether the restored EBS volume contains partitions such as:

- /dev/xvdf1
- /dev/xvdf127
- /dev/xvdf128

---

# Step 9: Display Filesystem UUID

## Command

```bash
sudo blkid
```

## Why this command?

Displays filesystem UUIDs.

This command helped identify that the restored XFS filesystem had the same UUID as the original root volume.

---

# Step 10: Check Disk Signature

## Command

```bash
sudo file -s /dev/xvdf
```

## Why this command?

Examines the disk signature without mounting it.

Used to determine whether the restored volume contained a valid filesystem.

---

# Step 11: Check Partition Signature

## Command

```bash
sudo file -s /dev/xvdf1
```

## Why this command?

Checks the filesystem information of the restored partition.

Useful for troubleshooting mount issues.

---

# Step 12: List All XVD Devices

## Command

```bash
sudo ls /dev/xvd*
```

## Why this command?

Lists all available XVD block devices.

Used to verify that the restored EBS volume was successfully attached.

---

# Step 13: Create Mount Point

## Command

```bash
sudo mkdir -p /restore
```

## Why this command?

Creates a directory named **/restore**.

This directory acts as the mount point for the restored EBS volume.

---

# Step 14: Initial Mount Attempt

## Command

```bash
sudo mount /dev/xvdf1 /restore
```

## Why this command?

Attempts to mount the restored EBS partition.

This command failed because both XFS filesystems had identical UUIDs.

---

# Step 15: Mount Using nouuid Option

## Command

```bash
sudo mount -o nouuid /dev/xvdf1 /restore
```

## Why this command?

Mounts the restored XFS filesystem while ignoring the duplicate filesystem UUID.

Since the restored volume was created from the root volume snapshot, both filesystems had identical UUIDs.

The **nouuid** option allows the restored volume to be mounted safely.

---

# Step 16: Verify Mounted Directory

## Command

```bash
ls /restore
```

## Why this command?

Displays the contents of the mounted restored volume.

This confirms that the filesystem has been mounted successfully.

---

# Step 17: Verify Project Folder

## Command

```bash
ls /restore/home/ec2-user/EBS_project
```

## Why this command?

Lists the files inside the restored project directory.

Used to confirm that **project.txt** exists after restoration.

---

# Step 18: Verify Restored File

## Command

```bash
cat /restore/home/ec2-user/EBS_project/project.txt
```

## Why this command?

Displays the contents of the restored file.

Matching output confirms that the Amazon EBS Snapshot restoration was successful.

Expected Output

```text
hello yash how are you doing Today, this is your 1st EBS project
```

---

# Step 19: Unmount Restored Volume

## Command

```bash
sudo umount /restore
```

## Why this command?

Safely unmounts the restored EBS volume before detaching it from the EC2 instance.

---

# AWS Console Operations

The following tasks were completed using the AWS Management Console.

## Create EBS Snapshot

Purpose:

Created a point-in-time backup of the EC2 root EBS volume.

---

## Create Volume from Snapshot

Purpose:

Created a new EBS volume using the previously created snapshot.

---

## Attach Volume

Purpose:

Attached the restored EBS volume to the running EC2 instance.

---

## Detach Volume

Purpose:

Safely removed the restored EBS volume after verification.

---

## Delete Volume

Purpose:

Deleted the restored EBS volume to avoid unnecessary AWS charges.

---

## Delete Snapshot

Purpose:

Removed the snapshot after successful verification.

---

## Terminate EC2 Instance

Purpose:

Terminated the EC2 instance after project completion.

This is an AWS cost optimization best practice.

---

# Troubleshooting Commands Used

| Command | Purpose |
|----------|---------|
| `lsblk` | Display attached block devices |
| `lsblk -f` | Display filesystem details |
| `sudo fdisk -l` | Show partition table |
| `sudo blkid` | Display filesystem UUID |
| `sudo file -s /dev/xvdf` | Inspect disk signature |
| `sudo file -s /dev/xvdf1` | Inspect partition filesystem |
| `sudo mount -o nouuid /dev/xvdf1 /restore` | Mount duplicate XFS filesystem |

---

# Key Learning

During this project, I learned:

- Creating Amazon EBS Snapshots
- Restoring EBS volumes from snapshots
- Linux disk and partition management
- Filesystem troubleshooting
- XFS duplicate UUID behavior
- Using the `nouuid` option with XFS
- Data verification after disaster recovery
- AWS cleanup and cost optimization best practices