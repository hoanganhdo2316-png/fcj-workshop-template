---
title: "Prepare the environment and external services"
weight: 2
chapter: false
pre: " <b> 5.2.2. </b> "
aliases:
  - /5-workshop/5.1-workshop-overview/5.1.2-services-used/
---

### Prepare the environment
1. Choose **Asia Pacific (Singapore)** (`ap-southeast-1`) and create the **VPC** using the configuration below.
2. Attach an **Internet Gateway** to the **VPC** and add a default route for the public subnets. Use separate security groups. Allow **RDS** TCP 5432 only from the **EC2** group and restrict SSH, if used, to the administrative IP.

### Macket's deployed VPC configuration

Create a **VPC** spanning **three Availability Zones (AZs)** with **six subnets**, three public and three private. Macket currently deploys resources in **one AZ**. The private subnets are for **Amazon RDS**. The public subnets are for **Amazon EC2** and use a route table with routes to the **Internet Gateway** and **S3 Gateway Endpoint**.

![Macket VPC resource map showing subnets, route tables, the internet gateway, and the S3 gateway endpoint](/images/5-Workshop/5.2-Prerequisite/macket-vpc-resource-map.png)

### Prepare the Apify Actor

Choose [Facebook Groups Scraper by Monkey D. Scraping](https://apify.com/monkey.d.scraping/facebook-groups-scraper), Actor identifier `monkey.d.scraping/facebook-groups-scraper`, to collect posts from public MacBook groups you are authorized to use.

In the **Input** tab, enter one sample group URL and set a low post limit for the first run. When captured, the Apify Console showed a reference price **from USD 0.69 per 1,000 group posts**. Check the price that applies to your account before starting the run.

![Monkey D. Scraping’s Facebook Groups Scraper and its displayed price in the Apify Console](/images/5-Workshop/5.2-Prerequisite/macket-apify-actor.png)

## AWS services

| Service | Role in Macket |
| --- | --- |
| **Amazon EC2** | Hosts the FastAPI backend and Nginx. |
| **AWS Systems Manager** | Provides an administrative shell on **Amazon EC2** through Session Manager when configured. |
| **AWS Lambda** | Calls the Apify API. The target architecture describes the `Skip Author` update flow. |
| **Amazon RDS for PostgreSQL** | Stores listings, classification results, and the `Skip Author` list. |
| **Amazon S3** | Stores listing images. |
| **Amazon Route 53** | Manages DNS for the Macket domain in the target architecture. |
| **Amazon CloudFront** | Serves the application through the Nginx origin on **Amazon EC2**, as recorded in the deployment guide. |
| **AWS WAF** | Associated with **CloudFront** in monitoring mode at the time of the documented check. |
| **Amazon VPC** | Separates the public application subnet from the private database subnet. |
| **Amazon Bedrock** | A planned option for seller classification once the project has access to suitable models. |
| **AWS Secrets Manager** | A planned secrets management integration to verify before including it in the demo. |
| **Amazon ECR** | Stores the container image for the **AWS Lambda** collection trigger. |
| **Amazon EventBridge** | A schedule was created to invoke **AWS Lambda**. It was `DISABLED` at the documented check. |
| **AWS CloudTrail** | The deployment guide records AWS management events in Event History. |
| **AWS IAM** | Manages permissions for the application and services to access AWS resources. |
| **Amazon CloudWatch** | Monitors **EC2** and **RDS** metrics, including EC2 memory and disk usage through the CloudWatch Agent. |

## External services

| Service | Role in Macket |
| --- | --- |
| OpenAI API | Classifies sellers using the system prompt and returns a JSON label for each post. |
| Apify | Collects posts from configured public Facebook groups and sends a webhook notification when results are ready. |
| Zalo OAuth | The planned sign-in method for Macket users. |
