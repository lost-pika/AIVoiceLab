# Day 3: Automated CI/CD Deployment

## 1. Objective

Implement an automated CI/CD pipeline for AIVoiceLab using GitHub Actions, GitHub Container Registry (GHCR), AWS IAM OIDC, AWS Systems Manager (SSM), and EC2.

The goal is to automatically validate code, build and publish a Docker image, and deploy that image to EC2 whenever code is pushed to the `devops/docker-setup` branch.

## 2. Architecture

Developer pushes code to GitHub → GitHub Actions CI → Docker image build → GHCR publishing → GitHub OIDC authentication → AWS SSM → EC2 deployment.

## 3. GitHub Actions

Workflow file: `.github/workflows/ci-cd.yml`

The workflow contains three jobs:

### Job 1: CI — Lint and Docker Build

- Checkout repository.
- Set up Node.js 22.
- Install frontend dependencies using `npm ci`.
- Run ESLint using `npm run lint`.
- Build the Docker image.

There is no dedicated automated test script in the frontend package at this stage.

### Job 2: Publish Docker Image to GHCR

- Authenticate to `ghcr.io` using `GITHUB_TOKEN`.
- Generate Docker image metadata and tags.
- Build and push the image to GitHub Container Registry.

Image repository:

`ghcr.io/lost-pika/aivoicelab-web`

Image tags include:
- `latest`
- `sha-<full-commit-sha>`

The EC2 deployment uses the immutable commit-specific tag rather than relying on `latest`.

### Job 3: Deploy to AWS EC2 through SSM

This job runs only after publishing succeeds and the repository variable `ENABLE_EC2_DEPLOY` is set to `true`.

It performs these operations:

1. Authenticate to AWS using GitHub OIDC.
2. Verify the AWS identity.
3. Send deployment commands to EC2 using AWS Systems Manager.
4. Fetch the latest branch changes.
5. Pull the commit-specific GHCR image.
6. Recreate the web container.
7. Display the running container status.

## 4. Secure AWS Authentication with OIDC

Created an IAM identity provider:

`https://token.actions.githubusercontent.com`

Created IAM role:

`AIVoiceLab-GitHub-Deploy-Role`

The trust policy restricts access to:
- Repository: `lost-pika/AIVoiceLab`
- Branch: `devops/docker-setup`
- Audience: `sts.amazonaws.com`

The role has permissions to send SSM deployment commands and retrieve their execution results.

No long-lived AWS access keys are stored in GitHub Actions.

## 5. AWS Systems Manager

EC2 instance role:

`AIVoiceLab-EC2-Role`

Attached policy:

`AmazonSSMManagedInstanceCore`

Verified:
- SSM Agent is running.
- EC2 appears as a managed node.
- Ping status is Online.
- AWS Run Command executes successfully.

## 6. GitHub Repository Variables

Configured:

| Variable | Purpose |
|---|---|
| `AWS_REGION` | AWS deployment region |
| `AWS_ROLE_ARN` | IAM role assumed through OIDC |
| `EC2_INSTANCE_ID` | Deployment target |
| `ENABLE_EC2_DEPLOY` | Enables or disables automated deployment |

The GHCR package was configured as Public so EC2 can pull the image anonymously.

## 7. Docker Compose Changes

The web service now uses:

`ghcr.io/lost-pika/aivoicelab-web:${IMAGE_TAG:-latest}`

The Compose configuration uses `pull_policy: always`.

The deployment command supplies the commit-specific `IMAGE_TAG`, pulls the new image, and recreates the web service.

The existing `.env` file remains on EC2 and is not committed to Git.

## 8. First Automated Deployment

Trigger commit:

`3084779`

Commit message:

`chore(deploy): trigger first automated EC2 deployment`

GitHub Actions completed all three jobs successfully.

| Job | Result |
|---|---|
| Lint and Docker Build | Success |
| Publish Docker Image to GHCR | Success |
| Deploy to AWS EC2 through SSM | Success |

Total workflow duration: 6 minutes 47 seconds.

## 9. Post-Deployment Verification

The EC2 web container ran:

`ghcr.io/lost-pika/aivoicelab-web:sha-30847799e217fe60e693a76f8e78324bf00e9e4b`

Container status:
- Web: Healthy
- Nginx: Healthy

HTTP checks:

- `curl -I http://localhost/` → HTTP 200
- `curl -i http://localhost/api/health` → HTTP 200

Health response:

`{"status":"ok","service":"frontend"}`

## 10. Important Lessons

- CI and CD are separate stages with different responsibilities.
- Docker image tags should identify specific builds.
- GHCR provides a central image registry.
- OIDC allows GitHub Actions to assume an AWS IAM role without storing long-lived AWS credentials.
- IAM trust policies should restrict which repository and branch can assume a role.
- SSM allows remote command execution without opening inbound SSH access for deployments.
- Health checks help verify application availability after deployment.
- Environment secrets must remain outside Git.

## 11. Day 3 Completion

Day 3 successfully implemented and verified automated CI/CD deployment from GitHub to AWS EC2.

Next: Day 4 — Monitoring, Logging, Observability, Resource Utilization, and Final Project Review.
