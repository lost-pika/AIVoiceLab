# Day 3 – GitHub Actions: Continuous Integration (CI)

## 1. Objective

The objective of Day 3 was to introduce Continuous Integration (CI) using GitHub Actions.

The workflow automatically validates the frontend code and builds a Docker image whenever changes are pushed to, or a pull request targets, the `devops/docker-setup` branch.

## 2. CI/CD Fundamentals

### Continuous Integration (CI)

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically validating them.

In this project, CI performs:

1. Checkout the repository.
2. Set up Node.js.
3. Install frontend dependencies.
4. Run ESLint.
5. Build the Docker image.

### Continuous Delivery and Continuous Deployment (CD)

CD automates the process of preparing or deploying validated application changes to an environment.

**Note:** Automated deployment to EC2 is a separate implementation step and is not included in this completed CI workflow.

## 3. GitHub Actions Architecture

GitHub Actions is GitHub's automation platform for running workflows in response to repository events.

Our workflow follows this sequence:

```text
Developer pushes code
        |
        v
GitHub Repository
        |
        v
GitHub Actions Trigger
        |
        v
Checkout Repository
        |
        v
Setup Node.js 22
        |
        v
Install Dependencies (npm ci)
        |
        v
Run ESLint
        |
        v
Build Docker Image
        |
        v
CI Result
```

## 4. Workflow Implementation

Created the following file:

`.github/workflows/ci-cd.yml`

```yaml
name: AIVoiceLab CI

on:
  push:
    branches:
      - devops/docker-setup
  pull_request:
    branches:
      - devops/docker-setup

jobs:
  ci:
    name: Lint and Docker Build
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        working-directory: frontend
        run: npm ci

      - name: Run ESLint
        working-directory: frontend
        run: npm run lint

      - name: Build Docker image
        run: docker build -f frontend/Dockerfile -t aivoicelab-web:ci .
```

## 5. Explanation of Workflow Components

### Triggers

- `push`: Runs the workflow when code is pushed to `devops/docker-setup`.
- `pull_request`: Runs the workflow for pull requests targeting that branch.

### Runner

`runs-on: ubuntu-latest`

GitHub provides an Ubuntu virtual machine to execute the workflow.

### Checkout

`actions/checkout@v4` downloads the repository code into the runner workspace.

### Node.js Setup

`actions/setup-node@v4` installs Node.js 22.

The npm cache uses `frontend/package-lock.json` as its dependency reference.

### Dependency Installation

`npm ci` installs dependencies using the lockfile.

Unlike `npm install`, it is designed for clean, reproducible CI installations and does not update the lockfile.

### ESLint

`npm run lint` executes the project's ESLint checks.

### Docker Build

```bash
docker build -f frontend/Dockerfile -t aivoicelab-web:ci .
```

- `-f`: Specifies the Dockerfile location.
- `-t`: Assigns a name and tag to the image.
- `.`: Uses the repository root as the build context.

The workflow builds the image but does not push it to a registry or deploy it.

## 6. Code Quality Issues and Fixes

The first local ESLint run reported:

- 3 errors.
- 18 warnings.

### Issue 1: State updates inside React effects

File: `frontend/src/components/credits/mock-checkout-modal.tsx`

The `react-hooks/set-state-in-effect` rule flagged state updates inside effects.

**Fix:** Refactored the modal so its stateful content component mounts only when the modal is open and the required payment pack is available. This allows the component's initial state to be established naturally on mount instead of resetting it through effects.

### Issue 2: Customer portal error state

File: `frontend/src/components/sidebar/CustomerPortalRedirect.tsx`

The component updated error state synchronously inside an effect when the Polar customer portal was disabled.

**Fix:** Derived the disabled-state error directly from the configuration and retained state updates for asynchronous failures.

### Final lint result

After these changes:

- ESLint errors: 0
- ESLint warnings: 18

The remaining warnings were not treated as blocking errors by the current ESLint configuration.

## 7. Git and GitHub Integration

The following files were committed:

- `.github/workflows/ci-cd.yml`
- `frontend/src/components/credits/mock-checkout-modal.tsx`
- `frontend/src/components/sidebar/CustomerPortalRedirect.tsx`

Commit message:

```bash
git commit -m "feat(ci): add GitHub Actions lint and Docker build"
```

Branch:

`devops/docker-setup`

The changes were pushed to the GitHub repository.

## 8. GitHub Actions Verification

Opened the repository's **Actions** tab and confirmed that the `AIVoiceLab CI` workflow was triggered by the push.

The workflow run took approximately four minutes.

The workflow contains these verification steps:

1. Checkout repository.
2. Setup Node.js.
3. Install dependencies.
4. Run ESLint.
5. Build Docker image.

**Final run status:** Confirm the green Success indicator in GitHub Actions before recording the workflow as passed.

## 9. Important Concepts Learned

- CI automates code validation after repository changes.
- GitHub Actions workflows are defined using YAML files.
- A workflow consists of events, jobs, runners, and steps.
- GitHub-hosted runners provide temporary execution environments.
- `npm ci` supports reproducible dependency installation.
- ESLint identifies code-quality and potential programming issues.
- Docker builds can be validated automatically in CI.
- A successful Docker build does not mean the image has been deployed.
- CI and CD are related but separate stages of a deployment pipeline.

## 10. Troubleshooting Reference

| Problem | Resolution |
|---|---|
| ESLint fails | Inspect the reported file and line, then fix the underlying issue. |
| npm dependency installation fails | Check the lockfile and Node.js compatibility. |
| Docker build fails | Inspect Dockerfile instructions, build context and required files. |
| Workflow does not trigger | Check the branch filters and workflow file location. |
| Workflow is still running | Open the job and inspect the currently executing step. |

## 11. Interview Questions

### Q1. What is CI/CD?

CI/CD is a collection of practices that automate software integration, validation, delivery and deployment.

### Q2. What is GitHub Actions?

GitHub Actions is GitHub's automation platform for building workflows triggered by events such as pushes, pull requests and scheduled events.

### Q3. What is a GitHub Actions runner?

A runner is the machine that executes workflow jobs. It can be GitHub-hosted or self-hosted.

### Q4. What is the difference between `npm install` and `npm ci`?

`npm install` can update the dependency lockfile. `npm ci` installs dependencies from the existing lockfile and is intended for clean, repeatable installations.

### Q5. Does building a Docker image mean the application is deployed?

No. Building creates an image. Deployment requires making that image available to the target environment and running it there.

### Q6. Why did we use GitHub-hosted runners?

They provide a managed environment for running CI jobs without maintaining our own runner infrastructure.

### Q7. Why is the Docker build part of CI?

It catches Dockerfile and image-build problems before deployment.

### Q8. What happens if a CI step fails?

The job normally stops at the failed step, and the workflow run is marked as failed unless the workflow explicitly handles that failure.

## 12. Day 3 Completion Summary

Implemented GitHub Actions-based Continuous Integration for AIVoiceLab.

The workflow automatically installs dependencies, checks code quality with ESLint and builds the frontend Docker image on relevant repository events.

**Completed scope:** Continuous Integration (CI).

**Remaining scope:** Automated deployment to EC2 (CD), to be implemented separately.