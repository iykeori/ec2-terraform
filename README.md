# Project 5: a Laravel app on EC2 with Auto Scaling

A three-tier website built entirely with Terraform: a public load balancer, private web servers in an Auto Scaling group, and a private MySQL database, spread across two Availability Zones. If a web server fails, AWS replaces it without anyone stepping in. Nest is a ready-made online shop with many sellers: a Laravel script built on the Botble CMS. It is the sample app here, and the work in this project is the cloud setup around it.

**In plain words:** visitors reach a public front door, which passes them to a web server they can't reach directly, which reads from a database that is locked away further still.

**Status:** deployed and confirmed working on 5 December 2026. The real output is in [How it went live](#how-it-went-live). Some files changed after that run: see [What was changed after the run](#what-was-changed-after-the-run).

## Architecture

```mermaid
flowchart LR
  user([Visitor]) -->|HTTPS| alb[Application Load Balancer<br/>public subnets, 80 redirects to 443]
  r53[Route 53] -.-> alb
  alb -->|HTTP 80| asg[EC2 web servers<br/>Auto Scaling group, 1 to 2<br/>private app subnets]
  asg -->|MySQL 3306| rds[(RDS MySQL 8.4<br/>private data subnets)]
  s3[(S3: app zip, SQL)] --> asg
  s3 --> fly[Flyway EC2<br/>runs once]
  fly -->|loads the schema| rds
  asg --> sns[SNS] --> mail([Email on scaling events])
```

Security groups allow traffic only along the chain: load balancer, then web servers, then database. You reach private servers through an EC2 Instance Connect Endpoint, so there is no bastion host and no SSH port open to the internet.

**How a web server starts:** its user data script installs Apache and PHP, downloads the app from S3, writes the database settings into `.env`, and starts Apache. The load balancer sends it visitors after five successful checks of `/index.php`.

## Words used here

| Word | Meaning |
|---|---|
| Terraform | A tool that builds cloud resources from code files. `apply` builds, `destroy` removes |
| Terraform state | The file where Terraform remembers what it built. It is kept in an S3 bucket, and a DynamoDB table stops two runs at once |
| Load balancer | The public front door. It spreads visitors across healthy servers |
| Auto Scaling group | Keeps a set number of servers running, and replaces any that fail |
| Private subnet | A part of the network that the internet can't reach directly |
| RDS | Amazon's managed database service. Here it runs MySQL |
| Flyway | A tool that runs SQL files in order. Here it creates the database tables once, from a small temporary server |
| SNS | Amazon's notification service. Here it sends the emails |

## Before you start

- Terraform 1.5 or newer (the version wasn't recorded for this project, but the same computer ran 1.5.7 the next day), AWS CLI v2 and an AWS CLI profile
- A public Route 53 hosted zone for your domain
- The AWS resources in [One-time setup](#one-time-setup)
- The secret `dev-secrets` in Secrets Manager, with `username`, `password` and `dbname`. Use only letters and numbers in the password, because the startup scripts paste it into shell commands
- **Your own app files.** The Nest app isn't included, so bring your own zip and SQL. The third file is in this folder:

| File | What it must be |
|---|---|
| `nest.zip` | A PHP/Laravel app. It unpacks to a folder named `nest/` holding `index.php`, an `.htaccess` that sends requests to `public/`, the PHP dependencies (`vendor/`) and a `.env` file. The `.env` needs an `APP_KEY` and the keys `APP_NAME`, `APP_URL`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`. The startup script fills in their values |
| `V1__nest.sql` | The SQL that creates your tables. Flyway needs this style of name |
| `NestAppServiceProvider.php` | Included. The startup script puts it in place of the app's `app/Providers/AppServiceProvider.php`. It makes Laravel write HTTPS links when `.env` has `APP_ENV=production`. If you customised yours, merge it into this file |

> **Run one Nest project at a time.** Projects 4, 5, 6 and 7 use the same resource names and the same `www` address, so destroy one before you build another.

> **Cost:** the NAT gateway, load balancer, EC2 and RDS are billed by the hour. Destroy the stack when you finish testing.

## One-time setup

Skip any part you already have. If you have no AWS CLI profile yet, create one with `aws configure --profile <your-profile>`. Then get the code and set your profile:

```bash
git clone https://github.com/iykeori/ec2-terraform.git
cd ec2-terraform
export AWS_PROFILE=<your-profile> AWS_REGION=us-east-1 AWS_PAGER=""
aws sts get-caller-identity      # shows your account if the profile works
```

**1. Create the state bucket and lock table:**

```bash
aws s3api create-bucket --bucket <your-state-bucket>
aws s3api put-bucket-versioning --bucket <your-state-bucket> \
  --versioning-configuration Status=Enabled
aws dynamodb create-table --table-name terraform-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

**2. Store the secrets.** Create a file named `dev-secrets.json` **outside this folder**:

```json
{
  "username": "admin",
  "password": "<letters and numbers only, 16 or more>",
  "dbname": "applicationdb"
}
```

```bash
aws secretsmanager create-secret --name dev-secrets --secret-string file://<path>/dev-secrets.json
rm <path>/dev-secrets.json
```

**3. Upload your files:**

```bash
aws s3api create-bucket --bucket <your-files-bucket>
aws s3 cp V1__nest.sql s3://<your-files-bucket>/V1__nest.sql
aws s3 cp nest.zip s3://<your-files-bucket>/nest.zip
aws s3 cp NestAppServiceProvider.php s3://<your-files-bucket>/NestAppServiceProvider.php
```

## Change these values

| File | Change |
|---|---|
| `backend.tf` | `bucket`, `dynamodb_table`, `profile` |
| `providers.tf` | `profile` |
| `terraform.tfvars` | `domain_name`, `alternative_names` |
| `alerts.auto.tfvars` | `operator_email`, where scaling alerts go. Create it with `cp alerts.auto.tfvars.example alerts.auto.tfvars`. Git ignores it |
| `terraform.tfvars` | `sql_script_s3_uri`, `web_files_s3_uri`, `service_provider_file_s3_uri` |
| `terraform.tfvars` | `amazon_linux_ami_id`, if you aren't in `us-east-1`. Images belong to one region |

To use another zip name, set `application_code_file_name`. The zip and the folder inside it must both use that name.

## Deploy

```bash
terraform init
terraform validate
terraform plan -out tfplan      # 45 to add
terraform apply tfplan
terraform output website_url
```

Then open the email from AWS and confirm the SNS subscription, or you won't get scaling alerts.

## Check that it works

```bash
curl -I http://www.<domain>        # 301, Location: https://...
curl -I https://www.<domain>       # 200
curl -I https://www.<domain>/.env  # 404
```

**See it heal itself.** Terminate the web server in the EC2 console. The Auto Scaling group starts a new one and emails you.

**Look inside a private server:**

```bash
aws ec2-instance-connect ssh --instance-id <instance-id> --profile <your-profile>
sudo tail -n 50 /var/log/cloud-init-output.log   # what the startup script did
```

## How it went live

These are the steps followed, with the real output from the terminal. `...` marks trimmed lines, and `<hidden>` replaces account details.

**1. Ran the first apply.** It stopped at the database, because RDS no longer offered that MySQL version.

```text
$ terraform apply
Plan: 45 to add, 0 to change, 0 to destroy.
...
│ Error: creating RDS DB Instance (app-db): operation error RDS: CreateDBInstance, https response errorStatusCode: 400, RequestID: <hidden>, api error InvalidParameterCombination: Cannot find version 8.0.43 for mysql
```

**2. Set `database_engine_version` to `8.4` and applied again.** The site came up. The output of this apply and of the database migration wasn't saved, so the checks below are the proof.

**3. Checked that HTTP sends visitors to HTTPS.**

```text
$ curl -I http://www.iykeori.com
HTTP/1.1 301 Moved Permanently
Server: awselb/2.0
Date: Sat, 05 Dec 2026 16:51:07 GMT
...
Location: https://www.iykeori.com:443/
```

**4. Checked that the settings file is private.** The 404 comes from the web server itself, so this also shows that HTTPS reaches the app through the load balancer.

```text
$ curl -I https://www.iykeori.com/.env
HTTP/2 404 
date: Sat, 05 Dec 2026 16:51:39 GMT
content-type: text/html; charset=UTF-8
server: Apache/2.4.66 (Amazon Linux)
```

The output of `terraform destroy` wasn't saved for this project.

### Problems met on the way

| Problem | Fix |
|---|---|
| RDS no longer offered MySQL 8.0.43 | Moved to 8.4 |
| The first version of `alb.tf` redirected port 80 to HTTP instead of HTTPS | Found in a code review. Its `protocol` was set to `HTTPS` before the check in step 3 |

## What was changed after the run

The output above is from the real run. These later changes are in this folder but **haven't been run on AWS yet**:

| Change | Why | Checked so far |
|---|---|---|
| The startup script no longer prints `.env` | It put the database password in the server's log | The script's syntax passes |
| The alert email moved to `alerts.auto.tfvars` | Keeps it out of Git | Terraform accepts it, and a simulated plan gives the same number of resources |
| `.gitignore` also covers saved plans | They can contain passwords | Tested with sample files |

## Destroy

```bash
terraform destroy
```

## If something goes wrong

| What you see | Cause and fix |
|---|---|
| `Cannot find version 8.0.43 for mysql` | RDS no longer offers that version. This project uses 8.4 |
| Site returns 502 or 503 | The web server is still installing. Check the cloud-init log above |
| Site redirects to `/install` | The database is empty. Read `/var/log/cloud-init-output.log` on the `dev-nest-data-migrate-ec2` server. It shuts itself down 7 minutes after the migration, so start it again first |
| Flyway error 3159 after a move to MySQL 9.7 | [9.7 accepts only TLS connections by default](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-ssl-connections.require-ssl.html), and 8.4 doesn't. Add `&useSsl=true&trustServerCertificate=true` to the Flyway URL, put the URL in quotes, and turn on TLS in the app |
| You changed a startup script and nothing happened | Running servers keep the old one. Terminate the web server so that the group starts a new one |

## Known limits

- There is no scaling policy, so the second server is used only for replacement. Add target tracking on CPU.
- Database credentials end up in user data and Terraform state. Fetch them from Secrets Manager at boot instead.
- The app files are writable by every user on the server (`chmod 777`). Limit that to `storage` and `bootstrap/cache`.
- The app and Flyway connect to the database without TLS.
- The servers have full S3 access. Limit it to reading one bucket.
- For production, add Multi-AZ RDS, a NAT gateway per Availability Zone and rolling instance refresh.

## Files

| File | Purpose |
|---|---|
| `terraform.tfvars`, `variables.tf` | Settings |
| `backend.tf`, `providers.tf` | Remote state and AWS provider |
| `vpc.tf`, `nat-gateway.tf` | Network |
| `security-group.tf`, `eice.tf` | Traffic rules and private SSH |
| `alb.tf`, `acm.tf`, `route-53.tf` | Load balancer, certificate, DNS |
| `asg.tf`, `deployment-script.sh.tpl` | Web servers and their startup script |
| `NestAppServiceProvider.php` | Makes the app write HTTPS links. You upload it to S3 |
| `rds.tf`, `secrets_manager.tf` | Database and its credentials |
| `db-migrate-server.tf`, `db-migrate-script.sh.tpl` | One-time Flyway migration |
| `ec2-profile-role.tf`, `sns.tf`, `outputs.tf` | S3 access, email alerts, outputs |
