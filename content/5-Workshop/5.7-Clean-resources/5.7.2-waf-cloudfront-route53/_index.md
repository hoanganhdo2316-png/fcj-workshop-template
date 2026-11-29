---
title: "AWS WAF, CloudFront & Route 53"
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
---

### Prerequisites

- Access to manage your domain and change its nameservers at your registrar.
- An AWS account with permission to manage **Route 53**, **AWS Certificate Manager (ACM)**, **CloudFront**, and **AWS WAF**. Nginx on **EC2** from Section 5.3 should already serve the web app and API.

### 1. Register the domain and delegate DNS to Route 53

1. At your registrar, check domain availability, complete registration, and verify registrant details as required. If you already own a domain, use that domain.
2. In **Route 53 → Hosted zones → Create hosted zone**, enter the domain and select **Public hosted zone**. For a domain already in use, copy the required `A`, `CNAME`, `MX`, and `TXT` records to the new zone before switching nameservers.
3. **Get the four Route 53 nameservers.** In **Hosted zones**, select your domain’s zone, open **View details → Hosted zone details**, and copy all four entries under **Name servers**. **Route 53** assigns these server names in the zone’s `NS` record. [Find a hosted zone’s nameservers](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/GetInfoAboutHostedZone.html).
4. Open your domain’s settings at your registrar, find **Nameservers**, and replace the existing list with the four entries you copied. Once DNS updates, run `nslookup -type=NS <your-domain>` and compare the result with **Route 53**. [Move DNS to Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/MigratingDNS.html).

![Example registrar settings showing four nameservers assigned by Amazon Route 53](/images/5-Workshop/5.7-Clean-resources/macket-inet-route53-nameservers.png)

### 2. Validate the domain and configure CloudFront

1. In **ACM** in **US East (N. Virginia)** (`us-east-1`), request a public certificate for `macket.io.vn` and any subdomains users will visit. Choose **DNS validation**, add the `CNAME` record supplied by ACM to the hosted zone, and wait for **Issued**. Keep the validation record for renewal. [ACM DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html).
2. Create a **CloudFront** distribution with a separate hostname for the Nginx custom origin, such as `origin.macket.io.vn`. Create a DNS record for that hostname pointing to the stable public IP of **EC2**. Set the origin protocol to **HTTPS only** and ensure the Nginx certificate covers the origin hostname. Add `macket.io.vn` under **Alternate domain names**, select the ACM certificate, and redirect viewer HTTP to HTTPS. [CloudFront TLS requirements](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html).
3. Create an `/api/*` behavior with the **CachingDisabled** cache policy. Under **Allowed HTTP methods**, select the seven-method option so **CloudFront** can forward the Apify webhook’s `POST` request. FastAPI handles the methods defined for each endpoint. Use an origin request policy to forward the query strings, cookies, and headers the API needs, including `X-Webhook-Token` for FastAPI to authenticate the webhook. [Cache behavior HTTP methods](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) · [Configure origin request policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-origin-requests.html).
4. Once the distribution deploys, create an **A – Alias** record in the hosted zone pointing the main domain to the distribution. Add an **AAAA – Alias** record if IPv6 is enabled. Open the website over HTTPS and check `/api/health` and a sample webhook delivery. [Route domain traffic to CloudFront](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html).

### 3. Create and test a blocking rule in AWS WAF

1. In **AWS WAF**, create a **Web ACL** in the **Global (CloudFront)** scope, set the default action to **Allow**, and associate it with the lab distribution.
2. To test blocking one address, create an **IP set** in the same **Global (CloudFront)** scope. Enter the test client’s public IP in CIDR format, using `/32` for a single IPv4 address. Add an **IP set match** rule referencing the set and start with **Count** to check whether it matches the intended requests. [Create a WAF IP set](https://docs.aws.amazon.com/waf/latest/developerguide/waf-ip-set-managing.html).
3. Visit the lab site from the test IP and inspect **Sampled requests** or the metrics in **CloudWatch**. Once the rule matches as intended, change it to **Block** on the lab distribution. Verify HTTP `403` from the test IP and continued access from another IP. Remove the test rule once verified. [Test and tune WAF rules](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html).

The workshop records Macket’s **AWS WAF** in **Count** mode at the documented check. The **Block** step above is an exercise for the lab distribution.
