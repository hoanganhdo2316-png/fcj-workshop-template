---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8 </b> "
---

**Period:** 02/11/2026 – 08/11/2026

## Data collection, AI Worker, and web interface

### Tasks carried out this week

| No. | Task | Start Date | Completion Date | Reference |
| ---: | --- | --- | --- | --- |
| 1 | Select a more cost-effective Apify Actor. Identify and organize high-activity Facebook groups. Configure collection parameters, sorting, post freshness, and seller exclusion rules. | 02/11/2026 | 02/11/2026 | [Apify Documentation](https://docs.apify.com/) |
| 2 | Develop the Python collector module to initiate scraping runs, retrieve datasets, normalize collected posts, and handle author information, image URLs, and post metadata. Implement duplicate detection and database ingestion logic. | 03/11/2026 | 03/11/2026 | [Apify API](https://docs.apify.com/api/v2) |
| 3 | Configure the Docker development environment and prepare the collector for containerized deployment. Develop the **AWS Lambda**-based execution workflow with a target collection interval of ten minutes. Review execution logs and error-handling mechanisms. | 04/11/2026 | 04/11/2026 | [Docker](https://docs.docker.com/), [**AWS Lambda**](https://docs.aws.amazon.com/lambda/) |
| 4 | Design the AI processing pipeline and classification criteria. Review collected Facebook posts to identify relevant listings, commercial advertisements, and individual seller characteristics. | 05/11/2026 | 05/11/2026 | — |
| 5 | Develop the AI Worker for processing collected posts. Establish classification stages and processing statuses. Review the vector embedding integration and its potential application to product matching. | 06/11/2026 | 06/11/2026 | [PostgreSQL](https://www.postgresql.org/docs/) |
| 6 | Develop FastAPI endpoints for retrieving collected posts and supporting product-based browsing. Integrate PostgreSQL queries with the application and review the **S3** media storage workflow. | 07/11/2026 | 07/11/2026 | [FastAPI Documentation](https://fastapi.tiangolo.com/) |
| 7 | Develop the Macket frontend with a marketplace-style interface. Organize electronics listings by product categories and MacBook models. Integrate frontend components with the backend APIs. | 08/11/2026 | 08/11/2026 | — |

### Achievements this week

Selected a more suitable Apify Actor, implemented the ingestion module, and developed the AI Worker, API, and Macket interface.
