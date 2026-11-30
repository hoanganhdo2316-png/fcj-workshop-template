---
title: "Clean up resources"
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

After the demo, back up any data and images you need. Confirm the account, **Asia Pacific (Singapore)** Region, and resource names or tags. Also check the global consoles for **AWS WAF**, **Amazon CloudFront**, and **Amazon Route 53**. For shared resources, remove only the demo configuration.

Before deleting resources, disable collection schedules in **Amazon EventBridge Scheduler**, turn off demo schedules and webhooks in Apify, and pause any GitHub Actions deployment still targeting the demo environment. Let active runs finish or cancel them.

### Cleanup order

The table prioritizes the largest cost sources in the Macket demo. If your setup differs, use the [cost estimate](../5.9-cost/5.9.1-estimate/) and **AWS Cost Explorer** figures to adjust the order.

| Priority | Service | Cleanup steps and charges to check |
| ---: | --- | --- |
| 1 | **Amazon RDS for PostgreSQL** | In **RDS → Databases**, select the demo DB, turn off deletion protection if enabled, and choose **Actions → Delete**. Create a final snapshot or keep automated backups only if you need recovery. After deletion, check **Snapshots** and **Automated backups → Retained**, including copies in other Regions if applicable. Retained snapshots and backups can still incur charges. [Delete an RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html) |
| 2 | **Amazon EC2** and **Amazon EBS** | Go to **EC2 → Instances → Instance state → Terminate instance**. Then check **Volumes**, **Snapshots**, and **AMIs**. Delete unused demo volumes, deregister demo AMIs, and remove associated snapshots you no longer need. Check Elastic IPs during the network cleanup below. [Terminate an EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html) |
| 3 | **AWS WAF** | In **WAF & Shield**, find the demo web ACL. Select **Global (CloudFront)** if it protects a distribution. Disassociate the ACL, then delete it if it was dedicated to the demo. Verify the ACL is gone because disassociation only removes it from the protected resource. [Delete a web ACL](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html) |
| 4 | **Amazon VPC** and public IPv4 addresses | Delete dedicated demo NAT gateways and interface endpoints if created. Go to **EC2 → Elastic IPs** and release unused demo addresses, including any address disassociated from a NAT gateway. Remove remaining demo endpoints and network configuration after dependent services are gone. For default or shared VPCs, check dependencies before removing individual demo components. [Delete a NAT gateway](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-working-with.html) |
| 5 | **Amazon CloudWatch** and **AWS CloudTrail** | In **CloudWatch → Log groups**, delete unneeded demo log groups or set an appropriate retention period. Remove demo dashboards, alarms, and dedicated metric collection settings if created. In **CloudTrail**, remove dedicated trails or event data stores you no longer need and check the log bucket. |
| 6 | **Amazon Route 53** | Delete DNS records dedicated to the demo. If the hosted zone is also demo-only, remove records other than the default NS and SOA records, then delete the zone. Check auto-renewal with the registrar if you intend to let the domain expire. Keep records serving the website or the submission report. [Delete a hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DeleteHostedZone.html) |
| 7 | **Amazon CloudFront** | In **Distributions**, select the demo distribution, choose **Disable**, wait for the change to deploy, then choose **Delete**. If it still serves the site or report, remove only the demo behavior and origin. [Delete a distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html) |
| 8 | **Amazon S3** and **Amazon ECR** | Empty and delete the demo bucket. If versioning was enabled, check old versions and delete markers. Abort incomplete multipart uploads if any. In **ECR → Repositories**, remove demo images or repositories after workloads stop using them. [Empty an S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html) |
| 9 | **AWS Lambda**, **Amazon EventBridge Scheduler**, and **AWS Secrets Manager** | Delete the disabled schedules and demo Lambda functions. Check their log groups. If you created dedicated secrets, schedule their deletion after confirming the applications that use them have stopped. |
| 10 | **AWS Systems Manager**, **AWS IAM**, and external services | Remove demo-only Systems Manager documents or schedules, roles, policies, and credentials. For **Amazon Bedrock** and external services such as the OpenAI API and Apify, review any dedicated configuration, stop scheduled jobs, and check for paid subscriptions or reserved capacity if applicable. |

### Verify after cleanup

1. Check **RDS**, **EC2**, **EBS**, NAT gateways, Elastic IPs, and global resources in the console. Check any other Regions where you ran tests.
2. Open **Billing and Cost Management → Bills** for charges by service and Region. In **Cost Explorer**, choose daily granularity and group by **Service** to look for new usage after cleanup. Check again after the data refreshes because billing data can lag and charges incurred before cleanup remain visible. [Cost Explorer documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
