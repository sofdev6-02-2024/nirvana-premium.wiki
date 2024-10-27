# Trunk-Based Development

## Table of Contents
1. [Introduction](#introduction)
2. [Core Principles](#core-principles)
3. [Workflow](#workflow)
4. [Best Practices](#best-practices)
5. [Continuous Integration](#continuous-integration)

## Introduction

Trunk-Based Development (TBD) is a version control methodology that prioritizes collaboration on a single main branch ("trunk" or "main"). This guide establishes the guidelines for implementing TBD in our development team.

## Core Principles

- **Single Source of Truth**: The `main` branch is always the single source of truth
- **Frequent Integration**: Daily commits to trunk
- **Frequent Deployments**: Continuous Delivery/Deployment

## Workflow

1. **Branch Creation**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b [branch-name]
   ```

2. **Development and Commits**
   ```bash
   git add .
   git commit
   ```

3. **Update with Main**
   ```bash
   git checkout main
   git pull origin main
   git checkout [branch-name]
   git rebase main
   ```

4. **Pull Request**
   - Create PR to main
   - Request code review
   - Ensure CI passes
   - Merge after approval

## Best Practices

### Code Reviews
- Daily reviews
- Maximum 400 lines per PR
- Use of automatic linters
- Documentation required for significant changes

### Integration
- No more than 1-2 days without integrating
- Short-lived branches (<24 hours ideal)
- Early conflict resolution

## Continuous Integration

### Required Pipeline
1. Lint
2. Unit Tests
3. Build

### Pipeline Requirements
- All tests must pass
- Code review approvals required
- No deployment with failing tests
- Automatic rollback on failure