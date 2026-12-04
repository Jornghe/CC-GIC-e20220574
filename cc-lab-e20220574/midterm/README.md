# Midterm Practical Exam — Variant 10 (Warm-Standby Failover with an Elastic IP and EBS)

- **Student name:** Kuoch Chyhang
- **Student ID:** e20220574
- **Learner Lab user name:** voclabs/user5623073=KUOCH_CHYHANG
- **Elastic IP address:** 184.194.28.97
- **Date completed:** 2026-12-04

## 1. Custom VPC
![ha-vpc subnet and route table](images/01-ha-vpc-subnet.png)

## 2. Data Volume on the Primary
![site-data mounted by UUID on web-primary](images/02-primary-volume-mounted.png)

## 3. Elastic IP on the Primary
![site-eip on web-primary](images/03-eip-on-primary.png)
![Notices served by web-primary](images/04-notices-from-primary.png)

## 4. Failover
![Primary stopped, volume on web-standby](images/05-volume-moved.png)
![site-eip on web-standby](images/06-eip-on-standby.png)
![Same notices served by web-standby](images/07-notices-from-standby.png)

## 5. Reboot Test
![Volume mounted after reboot](images/08-standby-after-reboot.png)

## 6. README Question
**Why us-east-1a, and what if the whole Availability Zone were lost (1–3 sentences):**

EBS volumes can only be attached to EC2 instances in the same Availability Zone, so web-standby must be in us-east-1a to receive the site-data volume during failover — moving a volume across AZs is not possible without first creating a snapshot. If the entire us-east-1a AZ were lost, we would restore the notices by creating a new EBS volume from the most recent snapshot of site-data in a different AZ (such as us-east-1b) and launching a replacement instance there.

## Clean-Up Confirmation
- [ ] `site-eip` released, `web-standby`, `web-primary`, `site-data`, `site-sg`, `ha-igw`, and `ha-vpc` deleted.
