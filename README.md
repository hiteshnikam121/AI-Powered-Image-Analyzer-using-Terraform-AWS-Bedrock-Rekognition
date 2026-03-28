# VISIO — AI-Powered Image Analyzer

**Built by Hitesh Nikam**

A full-stack serverless application I built to explore the intersection of **cloud infrastructure** and **AI/ML services** on AWS. VISIO takes any image you upload, identifies objects using computer vision, and generates a natural-language description — all powered by AWS Rekognition, AWS Bedrock, and provisioned entirely through Terraform.

![Architecture Diagram](docs/architecture.png)

---

## Table of Contents

- [Why I Built This](#why-i-built-this)
- [What It Does](#what-it-does)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Deployment](#deployment)
- [Usage](#usage)
- [Cleanup](#cleanup)
- [What I Learned](#what-i-learned)
- [Future Enhancements](#future-enhancements)
- [Connect With Me](#connect-with-me)

---

## Why I Built This

I wanted to build something that goes beyond a typical CRUD app — a project that combines **Infrastructure as Code**, **serverless architecture**, and **AI services** into one cohesive application. The idea was simple: upload a photo and let AI tell you what's in it. But the engineering behind it touches real-world cloud patterns — API design, IAM security, event-driven compute, and generative AI integration.

This project demonstrates my ability to:
- Design and implement a **serverless architecture** on AWS
- Write **Terraform** to provision cloud infrastructure from scratch
- Integrate multiple **AWS AI/ML services** (Rekognition + Bedrock) in a single pipeline
- Build a clean, responsive **frontend** that ties it all together

---

## What It Does

**VISIO** lets you upload an image through a modern web interface. Here's what happens under the hood:

1. The image is sent to **AWS Lambda** via **API Gateway** as a base64-encoded payload.
2. Lambda forwards the image to **AWS Rekognition**, which detects objects and labels (e.g., *Dog*, *Field*, *Sky*, *Flowers*).
3. Those labels are passed to **AWS Bedrock** (Mistral Small model), which generates a human-readable sentence like: *"A Border Collie running through a green field with yellow flowers under a blue sky."*
4. Both the labels and description are returned to the frontend and displayed in a clean UI.

The frontend is a single-page static site hosted on **Amazon S3**, and the entire stack — IAM roles, Lambda, API Gateway, S3 — is managed through **Terraform**.

---

## Architecture

```
User (Browser)
   |
   |--[Upload Image]-->  S3 (Static Website Hosting)
   |
   +--[Analyze Request]-->  API Gateway (REST API)
                                 |
                                 v
                           AWS Lambda (Python)
                            |---> AWS Rekognition  -->  Image Labels
                            +---> AWS Bedrock (Mistral)  -->  AI Description
                                 |
                                 v
                         JSON Response { labels, description }
```

### Request Flow

| Step | Component | What Happens |
|------|-----------|--------------|
| 1 | **Frontend (S3)** | User uploads an image via the VISIO web UI |
| 2 | **API Gateway** | Receives the POST request with base64-encoded image data |
| 3 | **AWS Lambda** | Decodes the image, orchestrates calls to AI services |
| 4 | **AWS Rekognition** | Analyzes the image, returns up to 10 labels (>=80% confidence) |
| 5 | **AWS Bedrock** | Mistral Small model generates a descriptive sentence from the labels |
| 6 | **Frontend** | Renders labels as tags and the AI description as text |

---

## Tech Stack

### AWS Cloud Services

| Service | Role in This Project |
|---------|---------------------|
| **AWS Lambda** | Runs the image analysis logic — zero servers to manage |
| **API Gateway** | REST endpoint that accepts image uploads from the frontend |
| **AWS Rekognition** | Computer vision service — detects objects, scenes, and labels |
| **AWS Bedrock** | Generative AI — Mistral Small model writes image descriptions |
| **Amazon S3** | Hosts the static frontend website |
| **AWS IAM** | Least-privilege permissions for Lambda to call Rekognition & Bedrock |

### Infrastructure as Code

| Tool | Role |
|------|------|
| **Terraform (HCL)** | Defines and provisions every AWS resource declaratively |

### Backend

| Technology | Role |
|------------|------|
| **Python 3.9** | Lambda runtime — lightweight and fast cold starts |
| **Boto3** | AWS SDK for Python — talks to Rekognition & Bedrock APIs |

### Frontend

| Technology | Role |
|------------|------|
| **HTML5 / CSS3 / Vanilla JS** | Single-page app with a dark, modern UI and smooth animations |
| **Google Fonts** | Playfair Display & DM Sans for clean typography |

---

## Project Structure

```
visio-ai-image-analyzer/
|
|-- README.md                       # You're reading this
|-- .gitignore                      # Ignores Terraform state, Python cache, IDE files
|
|-- docs/
|   +-- architecture.png            # Architecture diagram
|
|-- frontend/
|   +-- index.html                  # The VISIO web app (upload UI + results display)
|
|-- lambda/
|   +-- image_analyzer.py           # Core Lambda function (Rekognition + Bedrock calls)
|
+-- terraform/
    |-- main.tf                     # All infrastructure: IAM, Lambda, API Gateway, S3
    |-- variables.tf                # Input variables (region, project name, environment)
    |-- outputs.tf                  # Outputs: API URL, S3 website endpoint, bucket name
    +-- terraform.tfvars.example    # Sample config — copy to terraform.tfvars to get started
```

---

## Prerequisites

Make sure you have these set up before deploying:

- **AWS Account** with permissions to create Lambda, API Gateway, S3, IAM resources
- **AWS CLI** installed and configured (`aws configure`)
- **Terraform** v1.0 or later ([download here](https://developer.hashicorp.com/terraform/downloads))
- **Bedrock Model Access** — Enable the Mistral Small model (`mistral.mistral-small-2402-v1:0`) in the [AWS Bedrock console](https://console.aws.amazon.com/bedrock/)

> **Note:** Default region is `us-east-1`. Make sure Bedrock model access is enabled there.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/hiteshnikam/visio-ai-image-analyzer.git
cd visio-ai-image-analyzer
```

### 2. Configure Variables

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` if you want to customize:

```hcl
aws_region   = "us-east-1"
project_name = "ai-image-analyzer"
environment  = "dev"
```

### 3. Initialize Terraform

```bash
terraform init
```

---

## Deployment

### Step 1 — Deploy the Infrastructure

```bash
cd terraform
terraform plan       # Preview what will be created
terraform apply      # Deploy everything — type "yes" to confirm
```

After a successful apply, Terraform outputs:
- `api_gateway_url` — Your API endpoint
- `frontend_bucket_name` — S3 bucket name for the frontend
- `frontend_website_endpoint` — Public URL for the web app

### Step 2 — Update the Frontend API Endpoint

Open `frontend/index.html` and replace the `API_ENDPOINT` value with your `api_gateway_url` output:

```javascript
const API_ENDPOINT = 'https://<your-api-id>.execute-api.us-east-1.amazonaws.com/v1/analyze';
```

### Step 3 — Upload Frontend to S3

```bash
aws s3 sync ../frontend/ s3://<frontend-bucket-name> --content-type "text/html"
```

### Step 4 — Open the App

Visit the `frontend_website_endpoint` URL in your browser. You're live.

---

## Usage

1. Open the **VISIO** web app in your browser.
2. Click the upload area or drag-and-drop an image (PNG or JPEG).
3. Hit **"Analyze Image"**.
4. View the results:
   - **AI Description** — A natural sentence describing what's in the image.
   - **Detected Labels** — Tags like *Dog*, *Field*, *Grass*, *Sky*, *Flowers*.

---

## Cleanup

To tear down all AWS resources and stop incurring charges:

```bash
cd terraform
terraform destroy    # Type "yes" to confirm
```

This removes everything: Lambda, API Gateway, S3 bucket, IAM roles/policies, and all associated resources.

---

## What I Learned

Building this project gave me hands-on experience with:

- **Terraform** — Writing modular IaC to provision a multi-service AWS stack from scratch, handling dependencies between resources like API Gateway deployments and Lambda permissions.
- **Serverless Architecture** — Designing event-driven systems with Lambda + API Gateway, including CORS configuration and proxy integrations.
- **AWS Rekognition** — Using computer vision APIs to extract structured data (labels with confidence scores) from raw image bytes.
- **AWS Bedrock** — Integrating a generative AI model (Mistral Small) into a production-like pipeline, crafting prompts that produce consistent, natural output.
- **IAM Security** — Following the principle of least privilege — the Lambda role only has permissions for `rekognition:DetectLabels`, `bedrock:InvokeModel`, and CloudWatch Logs.
- **Full-Stack Thinking** — Connecting a polished frontend to a serverless backend, handling base64 encoding, error states, and async UI updates.

---

## Future Enhancements

Here's what I'm planning to add next:

- **CloudFront CDN** — HTTPS and global edge caching for the S3-hosted frontend
- **Multi-image Support** — Batch upload and analyze several images at once
- **Image History (DynamoDB)** — Persist analysis results so users can revisit past uploads
- **Authentication (Cognito)** — User sign-in with per-user image galleries
- **CI/CD Pipeline** — Automate Terraform deploys and frontend uploads via GitHub Actions

---

## Connect With Me

**Hitesh Nikam**

If you found this project interesting or have feedback, feel free to reach out:

- GitHub: [@hiteshnikam](https://github.com/hiteshnikam)
- LinkedIn: [Hitesh Nikam](https://linkedin.com/in/hiteshnikam)

---

> *"Infrastructure should be code. Intelligence should be a service. This project is both."* — Hitesh
