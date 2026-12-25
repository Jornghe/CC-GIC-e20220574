# Cloud Lab 8 Submission — Cost Estimation with AWS Pricing Calculator

- **Student name:** Kuoch Chyhang
- **Student ID:** e20220574
- **Learner Lab user name:** voclabs/user5623073=KUOCH_CHYHANG
- **Date completed:** 2026-12-25
- **Public estimate link:** https://calculator.aws/#/estimate?id=f71854a7628a850904afd92bed7ad4ae84ae4db3

---

## Services added

![My Estimate with all three services](images/01-services-added.png)

## Load Balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## EC2 configuration

![EC2 configuration](images/03-ec2.png)

## Summary

![Estimate summary](images/04-summary.png)

## CSV export

![CSV export dialog](images/05-csv-export.png)

## Share link

![Share dialog with public link](images/06-share-link.png)

---

## Questions

1. The estimate covers 12 months. Which service has the highest monthly cost, and why do you think it costs more than the others?

   Amazon RDS for MySQL has the highest monthly cost at $285.07. It costs more because it uses a Multi-AZ deployment with a db.m6g.large instance, which runs two database instances (primary and standby) for high availability, and includes 100 GB of storage.

2. You chose Multi-AZ for RDS. How does that affect the cost compared to a Single-AZ deployment?

   Multi-AZ runs a standby replica in a second Availability Zone, so AWS charges for two instances instead of one. The cost roughly doubles compared to Single-AZ.

3. The EC2 workload is set to Daily spike traffic with a peak of 2 instances. How does this affect the cost compared to running 2 instances all the time?

   With Daily spike traffic the second instance runs only during peak hours on weekdays, not 24/7. The total instance-hours billed are lower than running 2 instances continuously, so the cost is less.
