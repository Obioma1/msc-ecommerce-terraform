# E-Commerce Cloud Architecture: Serverless and EC2 Performance Evaluation

**MSc Computer Science Dissertation — York St John University, London Campus**

## Project Overview

This repository contains the Terraform configuration, application source code, architecture diagrams and load-testing resources used to implement and evaluate two AWS-based e-commerce architectures:

- A serverless architecture using Amazon API Gateway, AWS Lambda and Amazon DynamoDB.
- A traditional architecture using Amazon EC2, Application Load Balancer, EC2 Auto Scaling and Amazon DynamoDB.

The project investigates the effectiveness of serverless cloud architecture in reducing infrastructure costs and improving scalability during periods of peak traffic in e-commerce applications. The evaluation focuses on response time, throughput, scalability, request failure rates and infrastructure cost efficiency.

Both architectures are deployed in **AWS Europe (London), `eu-west-2`**, using Terraform for automated infrastructure provisioning and management.

> **Dissertation version:** the code and configuration that produced the reported results are tagged `v1.0-dissertation`. The dissertation provides the full research methodology, analysis, discussion and conclusions; this README summarises the implementation and results.

## Contents

1. [System Architecture](#1-system-architecture)
2. [Application Functionality](#2-application-functionality)
3. [Infrastructure Configuration](#3-infrastructure-configuration)
4. [Deployment Guide](#4-deployment-guide)
5. [Experimental Setup and Load Testing](#5-experimental-setup-and-load-testing)
6. [Experimental Performance Results](#6-experimental-performance-results)
7. [Infrastructure Monitoring and Scalability](#7-infrastructure-monitoring-and-scalability)
8. [Infrastructure Cost Evaluation](#8-infrastructure-cost-evaluation)
9. [Experimental Scope and Limitations](#9-experimental-scope-and-limitations)
10. [Infrastructure Teardown](#10-infrastructure-teardown)
11. [Security and Version Control](#11-security-and-version-control)
12. [Research Findings and Conclusion](#12-research-findings-and-conclusion)
13. [Academic Project Context](#13-academic-project-context)

## 1. System Architecture

### 1.1 Serverless Architecture

![Serverless architecture](docs/architecture/serverless-architecture.png)

*Figure 1. Serverless e-commerce architecture.*

Amazon API Gateway (HTTP API) forwards incoming API requests to three AWS Lambda functions responsible for product retrieval, shopping-cart operations and order placement.

Amazon DynamoDB stores application data, while Amazon S3 stores the frontend website, product images and other static assets. Amazon CloudFront delivers static website content to users, with Amazon S3 serving as its origin.

AWS Lambda automatically manages compute capacity in response to incoming requests, eliminating the need to provision and maintain application servers.

Amazon CloudWatch provides infrastructure monitoring and performance metrics, while AWS Cost Explorer supports infrastructure cost evaluation.

### 1.2 Traditional EC2 Architecture

![Traditional EC2 architecture](docs/architecture/traditional-architecture.png)

*Figure 2. Traditional EC2-based e-commerce architecture.*

The traditional architecture uses an Application Load Balancer to distribute incoming API requests across Amazon EC2 instances managed by an EC2 Auto Scaling Group.

In the October 2026 experiments the Flask application ran on Flask's built-in development server (a single process per instance). A supplementary experiment in December 2026 replaced it with Gunicorn (see Section 3.2). The EC2 instances execute the application logic using a Python Flask application and communicate with Amazon DynamoDB to retrieve and update application data. Amazon S3 and Amazon CloudFront provide frontend website hosting and content delivery.

The EC2 Auto Scaling Group adjusts compute capacity according to the configured CPU utilisation policy. Amazon CloudWatch provides infrastructure monitoring, resource utilisation metrics and scaling activity information, while AWS Cost Explorer supports infrastructure cost evaluation.

Both architectures implement equivalent API operations and use the same logical data layer to support comparative performance evaluation.

### 1.3 AWS Services and Components

| Component | Serverless Architecture | Traditional Architecture |
|---|---|---|
| API entry point | Amazon API Gateway (HTTP API) | Application Load Balancer |
| Application compute | AWS Lambda | Amazon EC2 |
| Application runtime | Python | Python Flask |
| Scaling mechanism | Lambda-managed concurrency | EC2 Auto Scaling Group |
| Database | Amazon DynamoDB | Amazon DynamoDB |
| Object storage | Amazon S3 | Amazon S3 |
| Content delivery | Amazon CloudFront | Amazon CloudFront |
| Infrastructure monitoring | Amazon CloudWatch | Amazon CloudWatch |
| Cost evaluation | AWS Cost Explorer | AWS Cost Explorer |
| Load testing | Locust | Locust |
| Infrastructure provisioning | Terraform | Terraform |
| Terraform remote state | Amazon S3 | Amazon S3 |

## 2. Application Functionality

The e-commerce application supports product browsing, shopping-cart management and order placement. Both architectures expose the following API endpoints:

| HTTP Method | Endpoint | Functionality |
|---|---|---|
| `GET` | `/products` | Retrieve the product catalogue |
| `POST` | `/cart` | Create or update shopping-cart data |
| `GET` | `/cart/{id}` | Retrieve shopping-cart information |
| `POST` | `/orders` | Submit an order |

The application uses three Amazon DynamoDB tables:

- `Products` — stores product catalogue information.
- `Carts` — stores shopping-cart information.
- `Orders` — stores customer order information.

The project focuses on application performance, scalability and infrastructure cost. Payment processing, customer accounts and production-grade authentication are outside the scope of the prototype.

## 3. Infrastructure Configuration

Terraform is used as the Infrastructure as Code (IaC) tool for provisioning and managing AWS resources. The configuration manages application compute, networking, storage, security permissions, load balancing, content delivery and remote state infrastructure.

### 3.1 AWS Lambda Configuration

The serverless architecture uses three Lambda functions (Get Products, Cart and Order). Each function is configured with 128 MB of memory. The Cart and Order functions have a configured timeout of 30 seconds.

### 3.2 EC2 Auto Scaling Configuration

| Setting | Configuration |
|---|---|
| EC2 instance type | `t3.micro` |
| Minimum instances | 1 |
| Initial desired instances | 1 |
| Maximum instances | 3 |
| Target CPU utilisation | 50% |
| Instance warm-up period | 300 seconds |
| Application port | 8080 |
| ALB health-check path | `/health` |

The Application Load Balancer distributes incoming requests across healthy EC2 instances, while the Auto Scaling Group adjusts compute capacity based on the configured CPU target-tracking policy.

Two baseline configurations were tested:

| Setting | Original baseline (October 2026) | Tuned baseline (3 December 2026) |
|---|---|---|
| Application server | Flask development server, single process | Gunicorn, 2 workers, `gthread`, 8 threads each, timeout 30 s |
| Minimum / desired instances | 1 / 1 | 2 / 2 |
| Maximum instances | 3 | 3 |
| Scaling policy | 50% CPU target tracking, 300 s warm-up | Unchanged |

The original baseline was not tuned for concurrency, so the October gap between the architectures reflects that configuration as well as the architectures themselves. The configuration files for the tuned baseline are in the tuned-baseline/ folder.

### 3.3 Terraform Remote State Management

Terraform uses an Amazon S3 remote backend with bucket versioning, encryption and native state locking to provide secure state storage, prevent conflicting state modifications and support state recovery.

The backend infrastructure is provisioned separately through a dedicated bootstrap configuration, allowing the application infrastructure to be deployed and destroyed independently. The remote backend is configured in `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "obiom-msc-ecommerce-terraform-state"
    key          = "ecommerce/terraform.tfstate"
    region       = "eu-west-2"
    encrypt      = true
    use_lockfile = true
  }
}
```

| Setting | Configuration |
|---|---|
| Backend type | Amazon S3 |
| AWS Region | `eu-west-2` |
| S3 bucket | `obiom-msc-ecommerce-terraform-state` |
| State object key | `ecommerce/terraform.tfstate` |
| Bucket versioning | Enabled |
| State encryption | Enabled |
| Native S3 state locking | Enabled |
| Force destruction | Disabled |
| Terraform destruction protection | Enabled |

The backend bucket is protected against accidental destruction:

```hcl
force_destroy = false

lifecycle {
  prevent_destroy = true
}
```

- `force_destroy = false` prevents Terraform from automatically deleting objects within the bucket during bucket destruction.
- `prevent_destroy` prevents Terraform from destroying the backend bucket while the rule remains in the configuration.
- Bucket versioning retains previous versions of the state file, supporting state recovery.

### 3.4 Native S3 State Locking

Native S3 state locking is enabled with `use_lockfile = true`. During operations that require locking, a temporary lock object is created alongside the remote state file:

```text
obiom-msc-ecommerce-terraform-state/
└── ecommerce/
    ├── terraform.tfstate
    └── terraform.tfstate.tflock
```

The lock prevents conflicting Terraform operations from modifying the same state concurrently and is released automatically when the operation completes normally. Native locking removes the need for a separate DynamoDB locking table; the DynamoDB tables used by the e-commerce application are independent of Terraform state management.

### 3.5 Repository Structure

```text
msc-ecommerce-terraform/
├── README.md
├── .gitignore
├── .terraform.lock.hcl
├── backend.tf
├── *.tf
├── bootstrap/
├── ec2/
│   └── user_data.sh
├── lambda/
│   ├── get_products/
│   ├── cart/
│   └── order/
├── frontend/
├── load-testing/
│   └── locustfile.py
└── docs/
    └── architecture/
        ├── serverless-architecture.png
        └── traditional-architecture.png
```

| Directory or File | Description |
|---|---|
| `bootstrap/` | Terraform configuration for provisioning the S3 remote backend |
| `backend.tf` | Main Terraform remote backend configuration |
| `*.tf` | Application infrastructure configuration |
| `ec2/` | EC2 application deployment and startup configuration |
| `lambda/` | Serverless application functions |
| `frontend/` | E-commerce frontend website files |
| `load-testing/` | Locust scripts and experimental test results |
| `docs/architecture/` | System architecture diagrams |
| `.gitignore` | Excludes sensitive and generated files from version control |
| `.terraform.lock.hcl` | Records Terraform provider dependency selections |

The root Terraform configuration manages the application infrastructure, while the `bootstrap/` directory manages the remote backend independently.

## 4. Deployment Guide

### 4.1 Prerequisites

- AWS account with appropriate IAM permissions
- AWS CLI
- Terraform v1.11 or later (native S3 state locking via `use_lockfile` is generally available from v1.11), subject to the project's configured version constraints
- Git
- Python
- Locust

AWS credentials must be configured securely outside the repository.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Obioma1/msc-ecommerce-terraform.git
cd msc-ecommerce-terraform
```

Repository access is required. To reproduce the dissertation results exactly, check out the tagged version:

```bash
git checkout v1.0-dissertation
```

### Step 2: Configure and Verify AWS Credentials

```bash
aws configure
```

Set the default AWS Region to `eu-west-2`, then verify the configured identity:

```bash
aws sts get-caller-identity
```

Ensure the correct AWS account and credentials are in use before provisioning infrastructure.

### Step 3: Provision the S3 Remote Backend

The S3 backend bucket must exist before the main Terraform configuration can be initialised.

```bash
cd bootstrap
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
aws s3 ls
cd ..
```

The bootstrap configuration maintains its own local Terraform state, which must be securely retained and excluded from version control. If the backend bucket already exists and is accessible, the bootstrap deployment does not need to be repeated. For deployment in another AWS account, configure a globally unique S3 bucket name and update both the bootstrap configuration and `backend.tf`.

### Step 4: Initialise the Main Terraform Configuration

```bash
terraform init
```

This initialises the S3 remote backend and installs the required providers.

### Step 5: Format and Validate the Configuration

```bash
terraform fmt -recursive
terraform validate
```

### Step 6: Generate the Execution Plan

```bash
terraform plan
```

Review the proposed infrastructure changes before deployment.

### Step 7: Deploy the Application Infrastructure

```bash
terraform apply
```

Review the execution plan before confirming. Terraform provisions the AWS resources required for both architectures.

### Step 8: Retrieve Infrastructure Outputs

```bash
terraform output
```

The outputs provide the API Gateway endpoint, the Application Load Balancer address and the CloudFront website URL. These addresses may change when the infrastructure is recreated.

### Step 9: Verify Remote State Storage

```bash
aws s3 ls s3://obiom-msc-ecommerce-terraform-state/ecommerce/
terraform state list
```

The state file is stored at `s3://obiom-msc-ecommerce-terraform-state/ecommerce/terraform.tfstate`. The application infrastructure is managed through this remote state, while the bootstrap infrastructure maintains a separate local state.

## 5. Experimental Setup and Load Testing

Locust generates concurrent user workloads against the serverless and EC2 endpoints. Both architectures were tested with the same Locust script and the same concurrency levels. Each workload scenario was run once per architecture.

### 5.1 Experimental Workloads

| Test Date | Concurrent Users | Approx. Duration | Architectures Evaluated |
|---|---:|---|---|
| 16 October 2026 | 400 | 10 minutes | Serverless and original baseline |
| 18 October 2026 | 200 | 15 minutes | Serverless and original baseline |
| 3 December 2026 | 400 | 10 minutes | Serverless and tuned baseline (supplementary) |

Both architectures were tested at the same workload level on the same date. The workload levels were tested on different dates.

### 5.2 Locust Configuration

| Setting | Value |
|---|---|
| Locust script | `load-testing/locustfile.py` |
| User behaviour | Closed-loop users; each journey sends one request to each of four endpoints: `GET /products`, `POST /cart`, `GET /cart/{id}`, `POST /orders` |
| Observed request mix | Lambda invocations were approximately 1 : 2 : 1 (product retrieval : cart operations : orders) |
| User spawn rate | 5 users per second (ramp of about 40 s for 200 users and 80 s for 400 users) |
| Wait time between tasks | 1 to 2 seconds per user |
| Load generator | Single laptop (HP EliteBook x360 1040 G8, Intel Core i7-1185G7, 31.7 GB RAM, Windows 11) on Wi-Fi, running Locust as a single process (`python -m locust`) |

Because one process on one laptop generated all traffic, the load generator may have limited the request rate it could produce at 400 users (see Section 9).

### 5.3 Install and Run Locust

```bash
pip install locust
locust -f load-testing/locustfile.py --host <TARGET_URL>
```

Replace `<TARGET_URL>` with the API Gateway endpoint or Application Load Balancer URL from the Terraform outputs. Open the Locust web interface at `http://localhost:8089` and configure the number of users, spawn rate and duration.

### 5.4 Evaluation Metrics

| Metric | Description |
|---|---|
| Total requests | Total number of recorded requests |
| Failed requests / failure rate | Number and percentage of unsuccessful requests |
| Mean, median, P95, P99 response time | Client-side request latency measures |
| Throughput | Average requests per second |
| Scalability | Ability to accommodate increased concurrent workloads |
| Infrastructure cost | AWS resource expenditure |
| Cost efficiency | Identified expenditure relative to recorded request volume |

Locust provides client-side measurements, Amazon CloudWatch provides infrastructure-level data, and AWS Cost Explorer provides billing information. Locust HTML reports, CSV exports, CloudWatch measurements and Cost Explorer records support the analysis.

## 6. Experimental Performance Results

### 6.1 October 2026: Serverless vs Original Baseline

| Performance Metric | Serverless (200 Users) | Original baseline (200 Users) | Serverless (400 Users) | Original baseline (400 Users) |
|---|---:|---:|---:|---:|
| Test date | 18 Oct 2026 | 18 Oct 2026 | 16 Oct 2026 | 16 Oct 2026 |
| Total requests | 365,203 | 90,017 | 263,909 | 75,733 |
| Failed requests | 0 | 0 | 0 | 709 |
| Failure rate (%) | 0.00 | 0.00 | 0.00 | 0.94 |
| Mean response time (ms) | 103.84 | 1,578.50 | 410.44 | 2,580.60 |
| Median response time (ms) | 83 | 1,000 | 370 | 1,400 |
| P95 response time (ms) | 210 | 4,800 | 670 | 7,800 |
| P99 response time (ms) | 240 | 7,200 | 770 | 10,000 |
| Average throughput (requests/s) | 405.63 | 99.99 | 439.07 | 126.12 |

*Source: Author's Locust experimental reports, 16 and 18 October 2026.*

At both workload levels the serverless architecture recorded lower response times and higher throughput. Both architectures recorded zero failures at 200 users; at 400 users only the serverless architecture did so, while the original baseline recorded 709 failures out of 75,733 requests (0.94%).

### 6.2 December 2026: Serverless vs Tuned Baseline (400 Users)

| Performance Metric | Serverless | Tuned baseline |
|---|---:|---:|
| Total requests | 316,549 | 243,590 |
| Failed requests | 0 | 21 |
| Failure rate (%) | 0.00 | 0.0086 |
| Mean response time (ms) | 295.07 | 544.95 |
| Median response time (ms) | 290 | 300 |
| P95 response time (ms) | 650 | 1,500 |
| P99 response time (ms) | 780 | 1,600 |
| Average throughput (requests/s) | 526.62 | 405.81 |

*Source: Author's Locust experimental reports, 3 December 2026.*

Against the tuned baseline the serverless mean response time was 45.9% lower and its throughput 1.30 times higher. The tuned baseline's mean was 78.9% lower and its throughput 3.22 times higher than the original baseline's, although those two tests were run on different days. Most of the October gap therefore reflects the original baseline's configuration, and the serverless advantage over a tuned baseline is much narrower.

### 6.3 Interpretation Notes

- Serverless response times were not constant: the mean rose from 103.84 ms at 200 users to 410.44 ms at 400 users in October, and was 295.07 ms at 400 users in December (28.1% lower than October; run-to-run variation).
- In December, Locust warned of CPU above 90% on the load-generating laptop during both runs, while CloudWatch showed Lambda duration and API Gateway latency flat. Client-side serverless latency at 400 users therefore includes load-generator effects.
- Each scenario was run once, so run-to-run variability was not measured.

These findings describe the specific experimental implementations and do not establish a universal performance advantage for serverless architectures.

## 7. Infrastructure Monitoring and Scalability

### 7.1 AWS Lambda Activity

CloudWatch monitoring for a three-hour period on 16 October 2026 recorded the following Lambda activity:

| Function | Invocations | Average Duration | Peak Concurrency | Errors | Throttles |
|---|---:|---:|---:|---:|---:|
| Get Products | 66,393 | 125 ms | 59 | 0 | 0 |
| Cart | 132,622 | 98.49 ms | 72 | 0 | 0 |
| Order | 66,256 | 162 ms | 53 | 0 | 0 |
| **Total** | **265,271** | — | — | **0** | **0** |

These measurements cover the selected CloudWatch monitoring period and may include requests outside an individual Locust test. Lambda execution duration represents function-level processing time and does not include all components of end-to-end HTTP response latency.

### 7.2 Serverless Scalability

Lambda manages concurrent executions automatically. As the workload increased from 200 to 400 users, average throughput rose from 405.63 to 439.07 requests per second, while mean response time rose from 103.84 ms to 410.44 ms. No request failures or Lambda throttling were recorded. These findings show that the architecture accommodated the tested workloads but do not establish its maximum scaling capacity.

### 7.3 EC2 Auto Scaling Activity (Original Baseline)

| Test | Date | Observed capacity change |
|---|---|---|
| 200 users | 18 October 2026 | 1 → 3 instances |
| 400 users | 16 October 2026 | 1 → 2 instances (scale-out approx. 18:24 UTC), then back to 1 (scale-in approx. 18:46 UTC) |

After the 400-user scale-in, the Auto Scaling Group had one healthy target and no unhealthy targets. These observations confirm that the CPU-based scaling policy was exercised during both workloads. However, the original baseline recorded increased latency and request failures at 400 users despite this scaling activity.

### 7.4 Request Failures and Reliability

At 400 users the original baseline recorded the following failures:

| Failure Type | Number of Failures |
|---|---:|
| HTTP 504 Gateway Timeout | 575 |
| HTTP 404 during order placement | 133 |
| Connection disconnection | 1 |
| **Total** | **709** |

The failures occurred between 18:18:41 and 18:21:27 UTC on 16 October 2026, before the scale-out activity began. The 133 HTTP 404 responses on `POST /orders` are a knock-on effect of failed cart creation: 137 cart requests timed out, so the following order requests referred to carts that did not exist. The same pattern appeared in December (3 cart failures and 3 order 404s). The available evidence does not establish the precise cause of the timeouts.

The serverless architecture recorded zero failures in all three tests. Zero failures during short experiments does not establish long-term reliability or availability.

### 7.5 December 2026 Monitoring

On 3 December 2026 the tuned baseline started with two instances (maximum three) and needed about five minutes to add its third instance. CloudWatch showed Lambda average duration (Cart 46.5 ms, Get Products 64.1 ms, Order 172.4 ms) and API Gateway latency (71.1 ms) flat throughout the serverless run, while Locust reported the client machine above 90% CPU (16:22:01 UTC during the baseline run, 16:46:08 UTC during the serverless run).

### 7.6 CloudFront and API Monitoring

Amazon CloudFront monitoring relates to frontend website requests and data transfer, which are distinct from the direct API requests generated by Locust. End-to-end API performance is evaluated using Locust measurements, supported by CloudWatch metrics.

## 8. Infrastructure Cost Evaluation

Infrastructure expenditure was evaluated using AWS Cost Explorer unblended billing records for 16 and 18 October 2026 and for 3 December 2026. Costs were classified as architecture-specific (serverless: API Gateway and Lambda; baseline: EC2, EBS and Elastic Load Balancing), shared or unattributed.

### 8.1 October 2026 Expenditure (Original Baseline)

| Cost Category | AWS Service | Cost (USD) |
|---|---|---:|
| Baseline | Amazon EC2 | 0.13561 |
| Baseline | Amazon EBS | 0.01150 |
| Baseline | Elastic Load Balancing | 0.33313 |
| **Baseline subtotal** | | **0.48024** |
| Serverless | AWS Lambda | 0.12610 |
| Serverless | Amazon API Gateway | 0.73139 |
| **Serverless subtotal** | | **0.85749** |
| Shared | Amazon DynamoDB | 0.57965 |
| Shared | Amazon S3 | 0.00062 |
| Shared | Amazon CloudFront | 0.00000 |
| Unattributed | Amazon VPC (public IPv4) | 0.16142 |

*Source: AWS Cost Explorer billing exports for 16 and 18 October 2026.*

### 8.2 Cost per 1,000 Requests

```text
Estimated cost per 1,000 requests =
(Identified infrastructure expenditure / Total recorded requests) x 1,000
```

| Test | Serverless (USD) | Baseline (USD) | Serverless requests | Baseline requests |
|---|---:|---:|---:|---:|
| October (original baseline) | 0.85749 | 0.48024 | 629,112 | 165,750 |
| December (tuned baseline) | 0.36735 | 0.14721 | 316,549 | 243,590 |

| Estimated cost per 1,000 requests | Serverless | Baseline |
|---|---:|---:|
| October (original baseline) | 0.00136 | 0.00290 |
| December (tuned baseline) | 0.00116 | 0.00060 |

In October the serverless architecture had higher absolute identified charges but about 53% lower cost per 1,000 recorded requests. In December, with a tuned baseline that was kept busier, the baseline's cost per 1,000 requests was lower than serverless. In December the only deployment that day ran from 15:55:50 to 18:10:02 UTC (2 hours 14 minutes), so the baseline was idle for about 92% of its deployment. December shared and unattributed charges were DynamoDB 0.41013, S3 0.00043 and VPC public IPv4 0.04650 (USD).

### 8.3 Interpretation and Limitations

- Serverless is charged per request, whereas the baseline is charged per hour, so the baseline's cost per request falls as it is kept busy. The cost advantage found in October therefore depends on baseline utilisation and traffic volume.
- The break-even traffic volume was not measured and no estimate is made.
- Cost Explorer records cover calendar days rather than the precise duration of individual Locust tests.
- The architectures processed different request volumes, and request totals include failed requests.
- Shared and unattributed charges are excluded from architecture-specific expenditure.
- AWS pricing and free-tier allowances may influence recorded expenditure.

The results therefore only partially support a cost-reduction claim: serverless was cheaper per request than the original baseline in October, but not than the tuned baseline at sustained load in December.

### 8.4 Terraform Remote Backend Cost

The S3 remote backend is retained independently of the application infrastructure. S3 charges depend mainly on stored data, API requests and data transfer rather than hourly compute capacity. State files and their historical versions generally require minimal storage, but retained versions and backend operations may still incur small ongoing charges.

## 9. Experimental Scope and Limitations

The evaluation compares two complete e-commerce architectures rather than benchmarking AWS Lambda against a single EC2 instance. Both implement equivalent API operations and use the same logical data layer but differ in compute provisioning, request routing, application execution and scaling mechanisms.

The findings are specific to the application implementation, AWS Region (eu-west-2), infrastructure configuration (including `t3.micro` instances, Auto Scaling limits of one to three instances and 128 MB Lambda functions), workload characteristics, test duration, load-generation environment and AWS pricing conditions.

Further limitations:

- Each scenario was executed once per architecture, so run-to-run variability was not measured.
- Only 200 and 400 concurrent users were tested, for approximately 15 and 10 minutes respectively. Maximum capacity was not established for either architecture.
- The original baseline ran on Flask's development server and was not tuned, so the October comparison favours serverless; the December tuned-baseline test is a single supplementary run at 400 users.
- The workload levels were tested on different dates, so comparisons across dates are indicative only.
- All load came from one laptop over Wi-Fi. Locust reported CPU above 90% in December, so the load generator may have limited serverless throughput at 400 users.
- Equivalent API functionality does not imply identical internal processing paths (for example, differences between the Lambda and Flask code).
- Lambda execution duration is not end-to-end HTTP latency, and CloudWatch and billing periods differ from individual Locust test durations.

These factors should be considered when interpreting the performance, scalability, reliability and cost findings.

## 10. Infrastructure Teardown

Destroy the application infrastructure after testing to minimise AWS charges. Export any application data and experimental results required for further analysis first.

### 10.1 Destroy the Application Infrastructure

```bash
terraform destroy
```

Review the destruction plan before confirming. Terraform removes the resources recorded in the main configuration's state.

### 10.2 Verify Infrastructure Teardown

```bash
terraform state list
terraform state pull
```

An empty `terraform state list` indicates Terraform is no longer tracking any application resources. Terraform state may contain sensitive information and must be handled securely. An empty state does not confirm the absence of resources created outside Terraform, so also review the AWS console and billing information for remaining resources or delayed usage charges.

### 10.3 Verify Remote Backend Retention

```bash
aws s3 ls s3://obiom-msc-ecommerce-terraform-state/ecommerce/
```

The remote state file remains in S3 after the application infrastructure is destroyed, and the temporary lock object is removed automatically when the operation completes normally. The backend bucket stays available for future deployments because it is managed independently through the bootstrap configuration.

**Do not execute `terraform destroy` inside the `bootstrap/` directory during routine application teardown.**

## 11. Security and Version Control

The project incorporates the following practices:

- Infrastructure as Code using Terraform
- Remote, encrypted and versioned state storage in Amazon S3
- Native S3 state locking
- Protection against accidental backend destruction
- Separation of application and backend infrastructure
- Secure AWS credential management
- Exclusion of sensitive and generated files from version control

Terraform state files, saved execution plans, AWS credentials and sensitive variable files must not be committed to GitHub. The `.gitignore` file should exclude:

```gitignore
# Terraform working directories
**/.terraform/*

# Terraform state files and backups
*.tfstate
*.tfstate.*

# Terraform execution plans
*.tfplan

# Terraform variable files
*.tfvars
*.tfvars.json

# Allow example variable files
!terraform.tfvars.example

# Terraform crash logs
crash.log
crash.*.log

# Generated Lambda deployment packages
*.zip

# Environment files
.env
.env.*
!.env.example

# Python generated files
__pycache__/
*.pyc
```

Saved Terraform execution plans with custom filenames must also be excluded. The provider lock file, `.terraform.lock.hcl`, should be committed to support consistent provider selections. The bootstrap Terraform state must be securely retained outside version control.

## 12. Research Findings and Conclusion

The experimental evaluation produced the following principal findings:

- Against the original (untuned) baseline in October, serverless achieved a mean response time 93.4% lower at 200 users and 84.1% lower at 400 users, with 4.1 and 3.5 times the throughput.
- At 400 users the original baseline recorded 709 failures (0.94%); serverless recorded none in any test.
- Against a tuned baseline in December (400 users), serverless still had a 45.9% lower mean response time and 1.30 times the throughput, with 0 failures against 21 (0.0086%). Most of the October gap therefore reflects baseline configuration.
- The EC2 baseline scaled automatically, but its October failures at 400 users occurred before scale-out began.
- Serverless cost about 53% less per 1,000 requests than the original baseline in October, but more than the tuned baseline in December (USD 0.00116 against 0.00060), because the baseline is charged per hour and the serverless architecture per request.

Overall, serverless showed better performance and request reliability under the tested workloads, with a narrower margin over a tuned baseline. The cost-reduction claim is only partially supported and depends on baseline utilisation and traffic volume.

The results do not establish that serverless architecture is universally faster, more scalable or less expensive than traditional infrastructure. Architecture selection should consider workload characteristics, application requirements, resource configuration and pricing.

## 13. Academic Project Context

### Dissertation Title

**Design and Performance Evaluation of a Serverless Cloud-Based Architecture for Reducing Infrastructure Cost and Improving Scalability During Peak Traffic in E-Commerce Applications**

**Programme:** MSc Computer Science

**Institution:** York St John University, London Campus

### Research Objective

The research investigates the effectiveness of serverless cloud architecture in reducing infrastructure costs and improving scalability during periods of peak traffic in e-commerce applications. The project combines cloud architecture design, Infrastructure as Code, AWS serverless computing, EC2 Auto Scaling, application development, automated load testing, infrastructure monitoring, performance evaluation, infrastructure cost analysis and Terraform remote state management.

This repository provides the application source code, infrastructure configuration, architecture documentation and experimental resources supporting the research. The dissertation provides the detailed methodology, performance analysis, cost evaluation, discussion of findings and conclusions.
