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