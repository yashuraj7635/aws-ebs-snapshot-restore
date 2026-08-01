# 🚀 AWS Project 8: Create EBS Snapshots and Restore an EC2 Instance

## 📌 Project Overview

This project demonstrates how to create an Amazon EBS Snapshot of an EC2 instance and restore data from it. The goal is to understand AWS backup and disaster recovery using Amazon Elastic Block Store (EBS).

---

## 🎯 Objective

- Launch an EC2 instance.
- Connect to the instance using EC2 Instance Connect.
- Create an EBS Snapshot.
- Restore the snapshot by creating a new EBS volume.
- Verify that the data has been restored successfully.

---
## 🏗️ Project Architecture

EC2 Instance
      │
      ▼
Root EBS Volume
      │
      ▼
Create Snapshot
      │
      ▼
Create New Volume
      │
      ▼
Attach to EC2
      │
      ▼
Mount Volume
      │
      ▼
Verify Data

---


## 🛠️ AWS Services Used

- Amazon EC2
- Amazon EBS
- Amazon EBS Snapshot
- EC2 Instance Connect
- Amazon Linux 2023

---

## 📂 Project Progress

### ✅ Step 1: Launch an EC2 Instance

An Amazon Linux 2023 EC2 instance was launched using the AWS Management Console.

**Configuration**

| Setting | Value |
|----------|-------|
| Instance Name | EBS-snapshot |
| AMI | Amazon Linux 2023 |
| Instance Type | t2.micro |
| Storage | 8 GB gp3 |
| Region | us-east-1 |

### Screenshot

![Launch EC2 Instance](screenshots/01-launch-instance.png)

---

### ✅ Step 2: Connect to the EC2 Instance

Connected securely to the EC2 instance using **EC2 Instance Connect** through the AWS Console.



---


## ✅ Step 3: Create Sample Data

After connecting to the EC2 instance, a sample text file was created. This file will be used later to verify that the restored EBS volume contains the same data after recovery.

### Commands Used

```bash
mkdir EBS_project
cd EBS_project
echo "Hello Yash, this is my first EBS Snapshot Project" > project.txt
cat project.txt
pwd
```

### Screenshot

![Create Sample Data](screenshots/02-create-sample-data.png)

---
---

## ✅ Step 4: Identify the EBS Volume

The root EBS volume attached to the EC2 instance was identified from the **Storage** tab. This volume will be backed up using an Amazon EBS Snapshot.

### Screenshot

![EBS Volume](screenshots/03-ebs-volume.png)

## ✅ Step 5: Create an EBS Snapshot

A point-in-time backup of the EBS volume was created using Amazon EBS Snapshots.

### Screenshot

![Create Snapshot](screenshots/04-create-snapshot.png)

---

## ✅ Step 6: Snapshot Created Successfully

The snapshot status changed to **Completed**, confirming that the EBS backup was successfully created.

### Screenshot

![Snapshot Completed](screenshots/05-snapshot-completed.png)

---

## ✅ Step 7: Create a New Volume from the Snapshot

A new Amazon EBS volume was created from the completed snapshot. This restored volume contains the backed-up data.

### Screenshot

![Create Volume](screenshots/06-create-volume.png)

---

## ✅ Step 8: Attach the Restored Volume

The restored EBS volume was attached to the running EC2 instance using the device name `/dev/sdf`.

### Screenshot

![Attach Volume](screenshots/07-attach-volume.png)

---

---

## ✅ Step 9: Attempt to Mount the Restored Volume

After attaching the restored EBS volume to the EC2 instance, I attempted to mount it using the default Linux mount command.

### Initial Command

```bash
sudo mkdir -p /restore
sudo mount /dev/xvdf1 /restore
```

### Error Encountered

```
mount: /restore: wrong fs type, bad option, bad superblock on /dev/xvdf1,
missing codepage or helper program, or other error.
```

### Analysis

To identify the root cause, I inspected the restored disk using the following commands:

```bash
lsblk -f
sudo blkid
sudo file -s /dev/xvdf
sudo file -s /dev/xvdf1
```

The investigation revealed that:

- The restored volume was using the **XFS** filesystem.
- Both the original root volume (`/dev/xvda1`) and the restored volume (`/dev/xvdf1`) had the **same filesystem UUID** because the restored volume was created from an EBS snapshot.

Linux does not allow mounting two XFS filesystems with the same UUID at the same time.

### Solution

The issue was resolved by mounting the restored volume using the **nouuid** option.

```bash
sudo mount -o nouuid /dev/xvdf1 /restore
```

### Screenshot

![Mounted Restored Volume](screenshots/8-restored-data.png)

---

## ✅ Step 10: Verify Restored Data

After mounting the restored EBS volume successfully, I verified that the backup data had been restored correctly.

### Commands Used

```bash
ls /restore

ls /restore/home/ec2-user/EBS_project

cat /restore/home/ec2-user/EBS_project/project.txt
```

### Output

```
hello yash how are you doing Today, this is your 1st EBS project
```

The output matched the original file that was created before taking the snapshot, confirming that the restoration process was successful.

### Screenshot

![Restored Data Verification](screenshots/8-restored-data.png)

---

## ✅ Step 11: Cleanup Resources

After verifying the restored data, all AWS resources created during the project were removed to avoid unnecessary AWS charges.

### Cleanup Activities

- Unmounted the restored volume

```bash
sudo umount /restore
```

- Detached the restored EBS volume
- Deleted the restored EBS volume
- Deleted the EBS Snapshot
- Terminated the EC2 instance

This follows AWS cost optimization and resource management best practices.

---

## 🎯 Project Outcome

This project successfully demonstrated the complete backup and recovery lifecycle of an Amazon EC2 instance using Amazon EBS Snapshots.

### Successfully Completed Tasks

- ✅ Launched an EC2 Instance
- ✅ Connected using EC2 Instance Connect
- ✅ Created sample data
- ✅ Identified the attached EBS volume
- ✅ Created an Amazon EBS Snapshot
- ✅ Created a new EBS volume from the snapshot
- ✅ Attached the restored volume
- ✅ Mounted the restored volume
- ✅ Verified restored data
- ✅ Cleaned up all AWS resources

---

## 📚 Key Learning

Through this project, I learned:

- Amazon EBS Snapshot creation and restoration
- Difference between EBS volumes and partitions
- Linux storage management using `lsblk`, `fdisk`, `blkid`, and `file`
- How AWS maps device names (`/dev/sdf` → `/dev/xvdf`)
- Understanding XFS filesystem behavior
- Resolving duplicate UUID issues using the `nouuid` mount option
- AWS disaster recovery best practices
- Importance of resource cleanup to avoid unnecessary AWS costs

---

## 📖 Additional Documentation

For complete troubleshooting, errors, and solutions, refer to:

- [Troubleshooting Guide](troubleshooting.md)

---


## 👨‍💻 Author

Yash Raj

GitHub: https://github.com/yashuraj7635

AWS Cloud & DevOps Enthusiast

----