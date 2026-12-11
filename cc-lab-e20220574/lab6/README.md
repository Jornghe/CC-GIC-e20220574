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

   When you click Upload, **Amazon S3** stores the file as an object and fires a PUT event notification to **AWS Lambda**. Lambda runs the `educative-lambda-function` using the **IAM** LabRole for permissions. The function copies the file into a type folder, deletes the original, then lists the bucket to count files by type. The `print()` calls send output to **Amazon CloudWatch Logs**, where the log events appear within seconds.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

   The function calls `copy_object`, which is also an object-create event. If the trigger used all create events, the copy would trigger the function again, causing an infinite loop. Using PUT means only a direct upload starts the function, not the function's own copy.

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

   It needs **AmazonS3FullAccess** to copy, delete, and list objects in the bucket, and **CloudWatchLogsFullAccess** so the function can write log events to CloudWatch Logs.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

   **AWS Lambda** runs the code. You pay per invocation and per GB-second of compute time the function uses. There is no charge when it is idle.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
