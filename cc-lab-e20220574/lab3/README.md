# Cloud Lab 3 Submission — AWS Storage Options

- **Student name:** Kuoch Chyhang
- **Student ID:** e20220574
- **Learner Lab user name:** voclabs/user5623073=KUOCH_CHYHANG
- **Date completed:** 2026-12-18

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

`nvme1n1`

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy?

   S3 blocks all public access by default. Turning off Block Public Access removes the blanket block, but it does not grant any access on its own. The bucket still had no policy allowing reads, so S3 returned 403. After adding the bucket policy with `s3:GetObject` for `Principal: *`, anyone could read objects in the bucket, and the website loaded.

2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`?

   The file would be gone. The root EBS volume is deleted when the instance is terminated by default. Only the additional Backup Volume persists independently of the instance lifecycle.

3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?

   A new EBS volume has no file system. We ran `mkfs` on `instance-1` to create an ext4 file system on the blank volume. When we moved it to `instance-2`, the file system and data were already on the volume, so running `mkfs` again would have erased everything.

4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?

   EFS is a network file system designed for parallel access — multiple instances connect to it over NFS at the same time. EBS is block storage attached directly to one instance at a time, like a physical disk. Instances connect to EFS through mount targets, which are NFS endpoints in specific subnets. An instance must be in the same subnet as a mount target to reach that endpoint over the network.

5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.

   (a) **S3** — object storage serves static files over HTTP at any scale without managing a server. (b) **EBS** — a database needs low-latency block storage attached directly to the instance. (c) **EFS** — multiple web servers can mount the same EFS file system at the same time and read the same files.

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.
