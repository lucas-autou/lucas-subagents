# Deployment Guide

## Overview
This guide covers the deployment process for the lucas-subagents project.

## Prerequisites
- Git installed
- GitHub account with repository access
- Node.js v18+ (if using JavaScript/TypeScript)
- Python 3.11+ (if using Python)

## Repository Setup

### 1. Initial Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/lucas-subagents.git
cd lucas-subagents

# Install dependencies (if applicable)
npm install  # For Node.js projects
pip install -r requirements.txt  # For Python projects
```

### 2. Environment Configuration
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env with your configuration
# Never commit .env to version control
```

## Branch Strategy

- `main` - Production branch (protected)
- `develop` - Development branch
- `feature/*` - Feature branches
- `hotfix/*` - Hotfix branches

### Creating a Feature Branch
```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
```

## Deployment Workflow

### 1. Development
```bash
# Make your changes
git add .
git commit -m "feat: add new feature"
git push origin feature/your-feature-name
```

### 2. Pull Request
- Create PR from feature branch to `develop`
- Automated checks will run:
  - Tests
  - Linting
  - Security scan
- Request code review

### 3. Staging Deployment
- Merge to `develop` triggers staging deployment
- Verify changes in staging environment

### 4. Production Deployment
- Create PR from `develop` to `main`
- Requires approval from code owners
- Merge triggers production deployment

## GitHub Actions

### Available Workflows
- `deploy.yml` - Main deployment pipeline
- `pr-checks.yml` - Pull request validations

### Secrets Configuration
Add these secrets in GitHub repository settings:
- `DEPLOY_KEY` - SSH key for deployment
- `API_KEY` - Application API key
- `DATABASE_URL` - Database connection string

## Environments

### Development
- Local development environment
- Debug mode enabled
- Uses `config/environments/development.json`

### Staging
- Pre-production testing
- Uses `config/environments/staging.json`
- Accessible at: `https://staging.yourapp.com`

### Production
- Live environment
- Uses `config/environments/production.json`
- Accessible at: `https://yourapp.com`

## Rollback Procedure

### Quick Rollback
```bash
# Revert the last deployment
git revert HEAD
git push origin main
```

### Manual Rollback
1. Identify the last known good commit
2. Create a hotfix branch
3. Deploy through standard process

## Monitoring

### Health Checks
- `/health` - Application health
- `/metrics` - Application metrics

### Logs
- Development: Console output
- Staging/Production: CloudWatch/Datadog

## Troubleshooting

### Common Issues

1. **Build Failures**
   - Check GitHub Actions logs
   - Verify all dependencies are installed
   - Run tests locally

2. **Deployment Failures**
   - Check deployment logs
   - Verify environment variables
   - Check service health

3. **Configuration Issues**
   - Verify environment-specific configs
   - Check secrets in GitHub
   - Validate JSON syntax

## Best Practices

1. Always test locally before pushing
2. Write descriptive commit messages
3. Keep PRs focused and small
4. Document breaking changes
5. Update tests for new features
6. Review security implications

## Support

For deployment issues:
1. Check GitHub Actions logs
2. Review this documentation
3. Contact the team lead
4. Create an issue in the repository