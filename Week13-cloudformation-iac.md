# Week 13 – CloudFormation and Infrastructure as Code

## 1. Purpose

The purpose of this activity was to practice using AWS CloudFormation to create, manage, troubleshoot, and correct cloud resources using Infrastructure as Code (IaC).

I used CloudFormation in the `us-east-1` Region to create an S3 bucket and an SQS queue. I also introduced an error into a separate template, reviewed the failure, corrected the YAML, and successfully redeployed it.

## 2. Successful Initial Deployment

**Stack:** `Week13-practice`  
**Region:** `us-east-1`  
**Final status:** `CREATE_COMPLETE`

The template created two resources:

| Logical ID | Resource type | Result |
|---|---|---|
| PracticeBucket | AWS::S3::Bucket | CREATE_COMPLETE |
| PracticeQueue | AWS::SQS::Queue | CREATE_COMPLETE |

The Outputs tab displayed the following:

- BucketName: `week13-practice-practicebucket-w1i0a3t33upf`
- QueueURL: `https://sqs.us-east-1.amazonaws.com/477210803315/Week13-practice-PracticeQueue-AOXvtMIc5MZ3`

Both resources were successfully created.

## 3. Failure Evidence and Root Cause

I created a separate test stack named `Week13error` in `us-east-1`.

I intentionally entered an invalid S3 bucket name in the template:

`BucketName: INVALID-BUCKET-NAME`

The CloudFormation Events tab showed:

- Logical resource: `PracticeBucket`
- Status: `CREATE_FAILED`
- Timestamp: December 2, 2026, at 6:34:49 PM
- Service error: "Bucket name should not contain uppercase characters"
- Handler error code: `InternalFailure`

CloudFormation then started a rollback. The stack eventually reached `ROLLBACK_COMPLETE`, and the failed bucket resource was deleted.

**Root cause:** The `BucketName` property contained uppercase letters. S3 bucket names must use lowercase letters.

I identified the cause by reviewing the first `CREATE_FAILED` event and comparing its error message with the value in my YAML template.

## 4. Correction and Verification

I corrected the template by changing:

- Original: `INVALID-BUCKET-NAME`
- Corrected: `week13-error-test-corrected`

I kept the resource type and other template settings the same.

I then uploaded the corrected YAML template and created another stack.

**Corrected stack:** `Week13errorfixed`  
**Region:** `us-east-1`  
**Created:** December 2, 2026, at 6:53:05 PM  
**Observed status:** `CREATE_COMPLETE`

The successful stack status confirmed that CloudFormation accepted the corrected template and created the resource.

I verified the successful deployment using the CloudFormation stack Overview. I have not yet recorded a separate template-validation command or completed cleanup.

## 5. Cleanup

The failed stack `Week13error` reached `ROLLBACK_COMPLETE`, and its failed bucket resource was deleted during rollback.

The successful stacks `Week13-practice` and `Week13errorfixed` have not yet been confirmed deleted. They still require cleanup through CloudFormation after the necessary screenshots and evidence have been saved.

I will not report cleanup as complete until I verify the deletion status.

## 6. Limits of Authority

I performed this work in the AWS Academy learning environment for practice. My work was limited to the resources and permissions provided in the lab.

As an intern, I would not make unapproved changes to production resources, delete resources outside my assignment, or change account-wide settings without authorization. I would review the template and deployment plan before making changes and document errors and results.

## 7. Connection to Virtualization

CloudFormation supports virtualization and cloud infrastructure management by allowing resources to be created through code instead of manually configuring each resource.

For example, an EC2 instance represents a virtual machine that runs on shared physical infrastructure. CloudFormation can define and manage virtual machines, networking, storage, and other cloud resources consistently.

The S3 bucket and SQS queue in this lab are managed AWS services rather than virtual machines. They still demonstrate how Infrastructure as Code can create and manage cloud resources in a repeatable way.

## 8. Lessons Learned

This activity taught me that even a small error in a template can cause a deployment to fail. Reviewing CloudFormation Events helped me identify the exact problem instead of guessing.

I also learned that correcting the YAML source is important because changing only a live resource does not fix the template that CloudFormation uses for future deployments.

Using Infrastructure as Code makes deployments more consistent, repeatable, and easier to troubleshoot.
