---
title: "CloudWatch & CloudTrail"
weight: 2
chapter: false
pre: " <b> 5.8.2. </b> "
---

Open **CloudWatch → Dashboards → Macket-Monitoring** to view **Amazon EC2** CPU, memory, and disk usage, plus **Amazon RDS** CPU, freeable memory, connections, free storage, and read/write latency. The dashboard also shows **AWS Lambda** invocations, errors, and duration. For **Amazon S3** bucket size and object count, go to **Metrics → All metrics → S3**. [Amazon S3 metrics in CloudWatch](https://docs.aws.amazon.com/AmazonS3/latest/userguide/metrics-dimensions.html).

![Macket-Monitoring dashboard in Amazon CloudWatch](/images/5-Workshop/5.5-Policy/macket-cloudwatch-dashboard.png)

**Technical logs.** Go to **Logs → Log groups** and open `/aws/lambda/<function-name>` to view **AWS Lambda** execution logs. Backend and AI Worker logs are available in **CloudWatch Logs** if log forwarding from **Amazon EC2** has been configured. [Lambda logging guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html).

Open **AWS CloudTrail → Event history** to inspect AWS resource management events.
