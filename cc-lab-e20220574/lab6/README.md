# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Kuoch Chyhang
- **Student ID:** e20220574
- **Learner Lab user name:** voclabs/user5623073=KUOCH_CHYHANG
- **Bucket name:** my-bucket-402668365061
- **Date completed:** 2026-12-11

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

I uploaded a JPG image file. The function created a `jpg/` folder and moved the file into it.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

   When you click Upload, **Amazon S3** receives the file and stores it as an object (a PUT event). S3 immediately fires the event notification to **AWS Lambda**, which starts the `educative-lambda-function`. Lambda uses **IAM** (LabRole) to assume the permissions needed to call the S3 API — it copies the object into the type folder, deletes the original, then lists the bucket to count files by type. The `print()` statements in the function send output to **Amazon CloudWatch Logs**, where the log stream is created if it does not exist, and the log events appear within seconds.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

   The function writes to the same bucket by calling `copy_object`, which is itself an object-create event. If the trigger listened to all create events, the copy would fire the function again, causing an infinite loop (or at minimum repeated failures as S3 refuses a same-key copy). Limiting to PUT means only a direct upload starts the function; the function's own copy does not.

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

   The role needs **AmazonS3FullAccess** (to copy, delete and list objects in the bucket) and **CloudWatchLogsFullAccess** (or the basic Lambda execution policy) so the function can write log events to CloudWatch Logs.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

   **AWS Lambda** runs the code on managed infrastructure that is fully invisible to you. You pay only for the number of invocations and the compute time (measured in GB-seconds) while the function is actually executing — there is no charge when it is idle.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
