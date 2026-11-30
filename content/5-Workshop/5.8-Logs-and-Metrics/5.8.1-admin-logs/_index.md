---
title: "Crawl and classification logs"
weight: 1
chapter: false
pre: " <b> 5.8.1. </b> "
---

**Scan History** shows each crawl's timestamp, run ID, status, collection counts, classification and extraction progress, displayed post counts, AI costs, and any errors.

![Macket Admin Scan History showing the status and progress of individual crawls](/images/5-Workshop/5.5-Policy/macket-admin-scan-history.png)

**AI Classification Logs** records the classification result for each post processed by AI. Search by **Post ID** or filter by **Seller Type** to see the seller category assigned to a post.

![Macket Admin AI Classification Logs with Seller Type and Post ID filters](/images/5-Workshop/5.5-Policy/macket-admin-ai-classification-logs.png)

After a few scans, Macket recorded **62 accounts classified as resellers** in the **Author Skip List**. On later scans, Macket can skip new posts from those accounts before calling the AI API. As the list grows, the system can save on API costs by reducing repeat classification and analysis.

![Macket Admin Author Skip List showing 62 accounts marked to skip](/images/5-Workshop/5.5-Policy/macket-admin-author-skip-list.png)
