# Week 14: Final Support Desk

## Ticket Summary

The Northpoint Education client environment deployed successfully, but the client website was unreachable from the internet.

## Symptom

The EC2 web server was running with public IP `18.205.236.210`, but:

`curl -I --max-time 10 http://18.205.236.210/`

returned:

`curl: (28) Connection timed out after 10003 milliseconds`

## Defect Located

The public route table `rtb-012ba373667575c20` contained only the local `10.60.0.0/16` route.

The expected default route `0.0.0.0/0` to Internet Gateway `igw-04dc9403b02b92011` was missing.

## Correction

I added the missing route:

`0.0.0.0/0 -> igw-04dc9403b02b92011`

The route then showed as active.

Because the instance originally booted without internet access, its Apache installation and startup had not completed. After network connectivity was restored, I completed the intended Apache setup through AWS Systems Manager.

## Verification

After the correction, I repeated:

`curl -I --max-time 10 http://18.205.236.210/`

and received:

`HTTP/1.1 200 OK`

The response showed `Apache/2.4.71 (Amazon Linux)`, confirming that the client site was reachable and functioning.

## Template Correction

The CloudFormation template must define a public default route using the public route table with:

- Destination: `0.0.0.0/0`
- Gateway: `ClientGateway`

This prevents the same networking defect from returning on future deployments.

## Lesson Learned

A CloudFormation stack reaching `CREATE_COMPLETE` does not guarantee that the environment is operational. The deployed network path must still be tested from the client perspective, and Infrastructure as Code must be corrected so a live fix is not lost during the next deployment.
