---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Macket

An AI-powered platform that helps electronics stores and resellers source used MacBooks on Facebook.

[Macket source code on GitHub](https://github.com/hoanganhdo2316-png/macket-aws)

## 1. Executive summary

Stores and resellers looking to buy devices directly from individuals often spend hours scrolling through Facebook, where most of the listings they see are spam posts from other stores. Well-priced listings can appear at any time and are easy to miss. Macket focuses on used Apple MacBooks and helps buyers find listings that are more likely to come from individual owners.

The platform collects posts from Facebook groups, detects duplicates, and uses an LLM to classify sellers. Buyers can filter the results and open the original post to contact the seller.

Macket is designed for the AWS Singapore Region. The project uses the OpenAI API for classification today and plans to evaluate **Amazon Bedrock** once it has access to suitable models.

## 2. Problem statement

**Current challenges**

- Large numbers of unclassified listings are scattered across Facebook groups, and other stores can buy well-priced devices soon after they are posted.
- Posts use free text for the model, specifications, price, and condition. The same listing can also appear in more than one group.
- Commercial listings can look like posts from individual owners, making it difficult to identify suitable sources.

**Proposed solution**

- Collect posts on a schedule and detect duplicates before processing.
- Apply seller classification criteria through a system prompt. Match known reseller IDs first to avoid classifying the same accounts repeatedly.
- Show listings in a searchable, filterable interface with links to the original posts.

## 3. Solution architecture

The target architecture runs in AWS Asia Pacific (Singapore), `ap-southeast-1`. It includes resources already deployed and components planned for later phases.

![Macket AWS solution architecture diagram](/images/2-Proposal/macket-workshop-architecture-final5.png)

**Main components**

- **Amazon Route 53**, **Amazon CloudFront** and **AWS WAF** handle DNS, content delivery and caching, and HTTP request filtering in the target architecture.
- **Amazon VPC** separates the public application subnet from the private database subnet. An internet gateway provides internet access for the application server, and security groups restrict database access to the application layer.
- **Amazon EC2** hosts the frontend, FastAPI backend, Nginx reverse proxy, AI worker, and search and user-management logic. The initial design uses one instance to control costs.
- **Amazon RDS for PostgreSQL** stores listings, products, sources, seller IDs, user accounts, and classifications. **Amazon S3** stores images and other unstructured data. The **S3 gateway endpoint** lets eligible EC2 traffic reach S3 over the AWS network.
- **Amazon EventBridge Scheduler** and **AWS Lambda** are designed to schedule and orchestrate collection. Lambda requests an Apify run, and the collection service sends posts to the backend API.
- **AWS IAM** and **AWS Secrets Manager** manage permissions and secrets. **Amazon CloudWatch** and **AWS CloudTrail** cover operational monitoring and AWS API auditing in the target architecture.

After collection, the backend checks for duplicate posts and known reseller IDs. The AI worker sends posts that still need classification to the model and receives a JSON result. The system stores the result in **Amazon RDS**, records newly identified reseller IDs for reuse, and serves matching listings through the web interface.

## 4. Technical implementation

- **Application and data.** The deployed foundation includes **Amazon EC2**, FastAPI, Nginx, domain access over HTTPS, and **Amazon RDS for PostgreSQL**. Backend connectivity to the database and the route table for the **S3 gateway endpoint** were verified.
- **Collection and classification.** The project tested collection through Apify. The AI worker sends post captions and classification criteria to the OpenAI API. The system prompt uses a small set of real examples from individual sellers and resellers. Classification accuracy still needs to be tested on new posts.
- **Secrets.** **AWS Secrets Manager** holds the OpenAI and Apify API keys and the database password.
- **Deployment and operations.** The deployment design uses Docker, GitHub Actions, and **Amazon ECR** for image builds, versioning, and rollout to **Amazon EC2** or **AWS Lambda**. Full CI/CD, scheduled collection, automated end-to-end AI processing, centralized monitoring, and advanced security controls remain in development.

## 5. Roadmap and milestones

### Phase 1 · Infrastructure foundation

- Set up **EC2**, **RDS**, **VPC**, and **S3**.
- Configure the domain, HTTPS, and backend API.
- Set up public and private database subnets and security groups.
- Integrate the **S3 gateway endpoint**.
- Test connectivity between components.

### Phase 2 · Automated data collection

- Complete the post collection module.
- Integrate the external collection service.
- Implement duplicate detection.
- Integrate **EventBridge Scheduler** and **AWS Lambda**.
- Complete post and image storage.

### Phase 3 · AI processing and classification

- Integrate the LLM through the OpenAI API and consider **Amazon Bedrock** when suitable model access is available.
- Define seller classification criteria in the system prompt.
- Complete the AI worker for automated post analysis.
- Test classification accuracy with real data.
- Refine the system prompt and optimize model costs.

### Phase 4 · Application development

- Complete the user interface.
- Develop listing and seller filters.
- Refine the search and results display.
- Test functionality across the system.

### Phase 5 · Security and operational optimization

- Complete CI/CD with GitHub Actions and **Amazon ECR**.
- Integrate **CloudFront** and **AWS WAF**.
- Refine access management with **IAM** and **Secrets Manager**.
- Set up monitoring with **CloudWatch** and **CloudTrail**.
- Test load and assess scalability.
- Review and optimize AWS operating costs.

## 6. Cost estimate and budget {#6-budget-estimate}

The estimate for the Macket demo is **USD 29.36**, based on the saved **AWS Pricing Calculator** estimate captured on **28 November 2026**. A dash (**—**) in the estimate column indicates that the screenshot does not show a separate amount for that service. The total comes from the screenshot’s **Estimated cost** summary.

The budget column retains the allowances previously planned from **AWS Cost Explorer** figures. A dash (**—**) indicates that no separate budget was set for the service.

| Service or cost group | Reference estimate (USD) | Budget (USD) |
| --- | ---: | ---: |
| **Amazon RDS for PostgreSQL** | — | 23.26–30.10 |
| **Amazon EC2** | 7.74 | 12.02–15.55 |
| **AWS WAF** | 2.82 | 4.03–5.21 |
| **Amazon VPC** | — | 3.67–4.75 |
| **Amazon Route 53** | 0.50 | 0.85–1.10 |
| **Amazon ECR** | — | 0.02–0.02 |
| **Amazon S3** | 0.00 | 3.00–10.00 |
| **Amazon CloudFront** | 0.09 | 5.00–20.00 |
| **AWS Secrets Manager** | 0.00 | 2.00–5.00 |
| **AWS Lambda** | 0.00 | 3.00–12.00 |
| **Amazon CloudWatch** | 0.86 | — |
| **Total** | **29.36** | **56.86–103.76** |

The budget includes a contingency because the recorded costs reflect demo usage. Low traffic allows **Amazon EC2** to run on a minimal configuration. Limited collection runs keep **Amazon S3** storage usage low, and **Amazon RDS** currently runs in Single-AZ mode. The contingency covers growth in traffic and data or a future Multi-AZ deployment.

![Saved AWS Pricing Calculator estimate showing a total of USD 29.36](/images/2-Proposal/macket-aws-pricing-calculator-nov-2026.png)

*Saved estimate in **AWS Pricing Calculator**.*

**Cost optimization**

- Use one **EC2** instance in the initial phase.
- Use Single-AZ **RDS** while the project has no high-availability requirement.
- Use **Lambda** for short orchestration tasks.
- Use an **S3 gateway endpoint**.
- Classify new posts only when needed and reuse known reseller IDs.
- Refine the system prompt to reduce unnecessary tokens.
- Choose a model appropriate for classification.
- Defer paid **NAT gateways** and **interface endpoints** until needed.
- Review running costs regularly.

## 7. Risk assessment

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Facebook policies or data structures change | Collection interruptions | Isolate the collection module and use permitted data sources |
| Dependence on the external collection service | New listings fail to appear | Add retries and logging, and standardize the integration interface |
| LLM misclassifies sellers | Buyers miss suitable listings | Evaluate sample results and refine the system prompt |
| Duplicate data | Higher storage and AI processing costs | Detect duplicates before processing |
| API keys or credentials leak | Unauthorized access and charges | Use **IAM** roles, **Secrets Manager**, and least privilege |
| Unauthorized database access | Data loss or disclosure | Use a private subnet, security groups, encrypted connections, and backups |
| **EC2** or **RDS** failure | Service interruption | Schedule backups, monitor resources, and define recovery procedures |
| AI and collection costs increase | Budget overrun | Limit the number of posts and control usage |
| Privacy and content usage rights | Legal risk | Respect data access permissions, limit stored personal information, and link to original posts |

## 8. Expected outcomes

### 8.1. Users

Macket aims to help stores and resellers spend less time sourcing used MacBooks and manually monitoring Facebook groups, while improving access to listings from people selling their own devices.

### 8.2. System

- Collect and refresh listings on a schedule.
- Classify individual sellers and resellers with an LLM.
- Adjust classification criteria through the system prompt.
- Offer one interface for searching and filtering posts.
- Separate compute, database, and object storage resources.
- Automate application deployment.
- Monitor operations, control access, and optimize running costs.

After validating the system in the used MacBook market, the project could expand to other categories of electronics.

### 8.3. Professional development

Through Macket, I apply AWS knowledge to a practical problem, including network infrastructure, application deployment, database management, AI integration, and operations automation. The project helps me practice balancing business requirements, security, performance, scalability, and cost when designing a system.
