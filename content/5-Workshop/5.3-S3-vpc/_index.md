---
title: "Set up EC2, RDS, and the application"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases:
  - /5-workshop/5.3-s3-vpc/5.3.1-launch-ec2/
  - /5-workshop/5.3-s3-vpc/5.3.2-create-rds/
  - /5-workshop/5.3-s3-vpc/5.3.3-deploy-web/
---

### Step 1. Launch EC2
In **EC2 → Launch instances**, choose Ubuntu Server 24.04 LTS x86-64 in Singapore. Attach the public subnet, application security group, and instance IAM role. Wait for the status checks, then connect and install Git, Python, a PostgreSQL client, and Nginx.

![EC2 launch settings showing Ubuntu Server 24.04 LTS x86-64 and the t3.micro instance type](/images/5-Workshop/5.3-S3-vpc/macket-ec2-launch.png)

*Example settings before launch: Ubuntu Server 24.04 LTS x86-64, `t3.micro`, and 8 GiB of storage.*

> **Production note.** If you expect to serve many real users, choose an **EC2** instance type with more RAM. Macket's **Amazon CloudWatch** metrics showed that `t3.micro` often had very little memory available and could easily reach its memory limit.

### Step 2. Create RDS PostgreSQL
Macket uses PostgreSQL to store structured data such as listings and accounts in tables while storing and querying flexible data such as Apify image lists and AI extraction results in `jsonb`. The backend uses `psycopg` and PostgreSQL `jsonb` queries, so switching engines would require changes to the ingestion and query code. [PostgreSQL documentation for `jsonb`](https://www.postgresql.org/docs/current/datatype-json.html).

![Amazon RDS Create database screen with PostgreSQL selected](/images/5-Workshop/5.3-S3-vpc/macket-rds-postgresql-create.png)

*The screenshot shows the PostgreSQL engine selection in **Amazon RDS**. For the workshop, choose **Full configuration** to set the networking options below.*

Create a DB subnet group from the private subnets. In **RDS → Create database**, select PostgreSQL and **Full configuration**, then choose Single-AZ (the demo uses one **EC2** instance in one AZ to limit costs) and set **Public access: No**. Select the DB subnet group and database security group. Connect from **EC2** with `sslmode=require`, run `SELECT 1;`, and prepare the schema for the selected source version.

<!-- IMAGE 03: Private RDS or SELECT 1 from EC2. -->

### Step 3. Deploy the application
Use the Docker Compose file included in the repository to run Macket’s two web services. You can run them on your computer or on the **EC2** instance from Step 1.

1. **Prepare the host and database.** Install Git, Docker, and Docker Compose. The host needs a TLS connection to PostgreSQL. If you use the private **RDS** database from Step 2, run the app on an **EC2** instance with database access. For a local run, use a test PostgreSQL database with TLS that the container can reach. To view listings, prepare a test database with the schema for your Macket version and sample data.

2. **Clone the repository and create a separate configuration file.** Run these commands on the host that will run the app.

   ```bash
   git clone https://github.com/hoanganhdo2316-png/macket-aws.git
   cd macket-aws
   ```

   Create `macket-backend.env` in your home directory, outside the repository. Replace the example values with your own.

   ```dotenv
   DB_HOST=your-postgresql-endpoint
   DB_PORT=5432
   DB_NAME=macket
   DB_USER=your_app_user
   DB_PASSWORD=your_database_password
   AWS_DEFAULT_REGION=ap-southeast-1
   MACKET_MEDIA_BUCKET=your-media-bucket
   ```

   `MACKET_MEDIA_BUCKET` identifies your media bucket. To display images, the backend needs permission to read the objects, for example through an **EC2 IAM** role. Add credentials only for the features you need to test and keep them in the separate environment file.

3. **Build and start the web services.** From the repository root, run these commands in Bash. In PowerShell, use `$env:MACKET_RUNTIME_ENV = Join-Path $HOME 'macket-backend.env'` and then run the two Docker commands below.

   ```bash
   export MACKET_RUNTIME_ENV="$HOME/macket-backend.env"
   docker compose up -d --build backend-api frontend
   docker compose ps
   ```

   Compose builds the backend and runs FastAPI via Uvicorn. The frontend image installs dependencies, builds the UI, and serves it with Nginx. Nginx forwards `/api/` requests to the backend over the Compose network. The only host port published for this check is web port `8080` on loopback.

4. **Verify the web app and database.** Open `http://127.0.0.1:8080` on the host running Compose, then check both endpoints.

   ```bash
   curl -fsS http://127.0.0.1:8080/api/health
   curl -fsS http://127.0.0.1:8080/api/db-health
   ```

   `/api/health` confirms the API is running. `/api/db-health` confirms the backend can reach PostgreSQL. Then open a sample listing to check the results and images. If a check fails, inspect `docker compose logs --tail=50 backend-api frontend`. For domain access on **EC2**, configure host Nginx to forward HTTPS traffic to `127.0.0.1:8080` and repeat the checks through your domain.

<!-- IMAGE 04: Site over HTTPS and health check. -->
