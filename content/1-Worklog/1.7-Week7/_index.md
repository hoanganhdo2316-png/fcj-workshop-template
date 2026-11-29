---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7 </b> "
---

**Period:** 26/10/2026 – 01/11/2026

## Macket infrastructure and Apify trials

### Tasks carried out this week

| No. | Task | Start Date | Completion Date | Reference |
| ---: | --- | --- | --- | --- |
| 1 | Design the AWS cloud architecture. Select appropriate AWS services, including **EC2**, **RDS**, **S3**, and **Lambda**. Review the proposed infrastructure and estimate operating costs. | 26/10/2026 | 26/10/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 2 | Configure the **Amazon VPC** environment, subnets, route tables, and Security Groups. Launch an **EC2** instance running Ubuntu and establish remote access through SSH. | 27/10/2026 | 27/10/2026 | [**Amazon VPC**](https://docs.aws.amazon.com/vpc/) |
| 3 | Deploy **Amazon RDS** PostgreSQL, configure database access permissions, and establish connectivity between **EC2** and **RDS** using an encrypted connection. | 28/10/2026 | 28/10/2026 | [**Amazon RDS**](https://docs.aws.amazon.com/rds/) |
| 4 | Initialize the FastAPI backend, configure SQLAlchemy and PostgreSQL drivers, and implement health-check endpoints. Investigate and resolve database integration and embedding test errors. | 29/10/2026 | 29/10/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 5 | Configure **Amazon S3** for media storage. Set up Nginx as a reverse proxy and run the backend as a systemd service. | 30/10/2026 | 30/10/2026 | [**Amazon S3**](https://docs.aws.amazon.com/s3/) |
| 6 | Point the `macket.io.vn` domain to the server and enable HTTPS using Certbot. | 30/10/2026 | 30/10/2026 | [Certbot](https://certbot.eff.org/) |
| 7 | Research open-source Facebook crawling libraries and test an initial crawler implementation. Encounter dependency and JSON parsing errors during installation and evaluate alternative solutions. | 31/10/2026 | 31/10/2026 | [GitHub](https://github.com/) |
| 8 | Evaluate Apify Facebook Groups Scraper Actors. Test the initial Actor and identify limitations related to scraping costs and the high proportion of commercial seller posts. | 01/11/2026 | 01/11/2026 | [Apify Store](https://apify.com/store) |

### Achievements this week

Set up the infrastructure, connected the backend to PostgreSQL, and made the basic interface accessible through `macket.io.vn`. Initial trials identified limitations in the collection approach.
