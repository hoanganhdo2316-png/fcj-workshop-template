---
title: "Configure Lambda"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

See [5.4 – Developer workflow](../5.6-cleanup/) for how Macket uses Docker and **Amazon ECR**.

1. **Prepare.** Create a private **Amazon ECR** repository called `macket-apify-collector` in Singapore. Create the **AWS Lambda** function in the same Region.

2. **Build and push.** From the repository root, use Bash or Git Bash with Docker Buildx and an authenticated AWS CLI.

   ```bash
   REGION=ap-southeast-1
   ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
   REGISTRY="$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"
   IMAGE_URI="$REGISTRY/macket-apify-collector:lab-$(git rev-parse --short HEAD)"

   aws ecr get-login-password --region "$REGION" |
     docker login --username AWS --password-stdin "$REGISTRY"
   docker buildx build --platform linux/amd64 --provenance=false --load \
     -f apify/Dockerfile.lambda -t "$IMAGE_URI" apify
   docker push "$IMAGE_URI"
   printf '%s\n' "$IMAGE_URI"
   ```

3. **Create the function.** Select **Container image**, use the printed `IMAGE_URI`, choose `x86_64`, and attach a role with logging permissions, for example through `AWSLambdaBasicExecutionRole`. The function needs HTTPS access to Macket and Apify. Under **Environment variables**, set:

   - `COLLECTOR_CONFIG_URL` to `https://your-domain.example/api/collector/config`.
   - `COLLECTOR_CONFIG_TOKEN` to the value configured on the backend.

4. **Test.** Enable a sample Facebook group and test with `{"dry_run": true}`. A `DRY_RUN` response confirms the function can read its configuration without starting Apify. After configuring the webhook in [5.6 – Data flows](../5.5-policy/), test with `{}`, a low post limit, and the schedule disabled. Open `/aws/lambda/<function-name>` in **CloudWatch Logs** and match the `run_id` to **Apify → Runs**.

[Create a Lambda function from a container image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html).

<!-- IMAGE 07: Lambda image source, Scheduler target, or run log. -->
