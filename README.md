# RMF CI/CD Pipeline

GitHub Actions workflows for continuous integration and deployment.

## Workflows

### CI/CD Pipeline (`ci-cd.yml`)

Automated build, test, and deployment pipeline:

1. **Test Stage**
   - Runs tests for API and Frontend
   - Validates code quality
   
2. **Build Stage**
   - Builds Docker images
   - Pushes to Amazon ECR
   - Tags with commit SHA and 'latest'
   
3. **Deploy Stage**
   - Updates ECS services
   - Forces new deployment with latest images

**Triggers**: Push to `main` or `develop`, Pull requests

### Security Scanning (`security-scan.yml`)

Comprehensive security scanning:

1. **Dependency Scanning**
   - npm audit for Node.js dependencies
   - Checks for known vulnerabilities
   
2. **Docker Image Scanning**
   - Trivy scanner for container vulnerabilities
   - Uploads results to GitHub Security
   
3. **Infrastructure Scanning**
   - tfsec for Terraform security issues
   - Validates AWS resource configurations

**Triggers**: Push, Pull requests, Weekly schedule

## Setup

### Required Secrets

Configure these secrets in GitHub repository settings:

- `AWS_ACCESS_KEY_ID`: AWS access key for deployment
- `AWS_SECRET_ACCESS_KEY`: AWS secret key
- `ECR_REGISTRY`: ECR registry URL (e.g., `123456789.dkr.ecr.us-east-1.amazonaws.com`)

### Repository Setup

1. Enable GitHub Actions in repository settings
2. Configure branch protection rules for `main`
3. Set up required status checks
4. Configure deployment environments (optional)

## Usage

Workflows run automatically on:
- Push to `main` or `develop` branches
- Pull request creation/update
- Weekly security scans (Sunday 00:00 UTC)

## Manual Triggers

Some workflows support manual triggering via workflow_dispatch.

## Monitoring

- View workflow runs in GitHub Actions tab
- Check Security tab for vulnerability alerts
- Review deployment logs in AWS ECS console
