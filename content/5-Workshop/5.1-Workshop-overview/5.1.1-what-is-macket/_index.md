---
title: "What is Macket?"
weight: 1
chapter: false
pre: " <b> 5.1.1. </b> "
aliases:
  - /5-workshop/5.1-workshop-overview/5.1.3-architecture/
---

Macket is a tool that helps computer shops and buyers source used MacBooks. It gathers listings from public Facebook groups focused on MacBooks and uses AI to identify posts likely to come from individual sellers. Buyers can filter by model and open the original post to contact the seller.


### a. The problem

To find a suitable MacBook, buyers often monitor several Facebook groups and spend hours scrolling each day. About 90% of the posts they encounter are spam listings from other stores.

The model, specifications, price, and condition are often scattered throughout the post. The same listing can appear in several groups, and posts from individual sellers can be hard to distinguish from those by stores and resellers.

A well-priced MacBook may sell while buyers are still sorting through those posts.

### b. Proposed approach

Macket gathers listings in one place, checks for duplicates, and classifies sellers. Buyers can then focus on posts for the models they are looking for.


For shops that buy used devices regularly, finding listings is a daily task. Macket offers two practical benefits:

- **Less time spent sourcing.** Buyers can review a filtered list instead of checking each group and reading duplicate posts.
- **Earlier access to suitable listings.** Finding a match sooner gives a shop more time to contact the seller, ask about the device's condition, and decide whether to buy.

Willingness to pay depends on how much time Macket saves and how many useful purchase opportunities it surfaces. Both can be measured when the product is tested with shops.

### c. Solution architecture

Macket has two main data flows:

**Post collection and processing**

1. **Amazon EventBridge Scheduler** invokes **AWS Lambda** on the configured schedule. **Lambda** calls the Apify API to start a crawl.
2. When the crawl finishes, Apify sends a webhook notification.
3. The backend on **Amazon EC2** retrieves the data from Apify and calls the OpenAI API.
4. The LLM classifies the posts.
5. Posts and related data are stored in **Amazon RDS for PostgreSQL**. Images are stored in **Amazon S3**.

**User-facing flow**

1. The user opens Macket over HTTPS. **Amazon CloudFront** routes requests to Nginx on **Amazon EC2**, with **AWS WAF** attached to CloudFront to inspect traffic.
2. Nginx serves the web interface and forwards `/api/` requests to FastAPI.
3. FastAPI retrieves eligible listings from **Amazon RDS for PostgreSQL** and returns listing data with presigned image URLs valid for 15 minutes.
4. The browser uses the presigned URLs to download images directly from **Amazon S3**.
5. The user filters listings by MacBook model and opens the original Facebook post to contact the seller.

In the target architecture, users can sign in with Zalo OAuth. FastAPI handles the callback after the user authorizes access on Zalo.

![Macket AWS solution architecture diagram](/images/2-Proposal/macket-aws-architecture.png)

See the [Macket Proposal](../../../2-proposal/) and [AWS environment setup](../../5.2-prerequiste/).
