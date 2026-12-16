# Databricks Asset Bundles: CI/CD for Databricks

A project showing how to manage and deploy Databricks resources (jobs, pipelines, clusters and notebooks) as code with **Databricks Asset Bundles (DAB)**. Everything is defined in YAML, versioned in Git and deployed with the Databricks CLI across Dev, Test and Prod.

---

## Table of Contents
1. [What Are Asset Bundles](#what-are-asset-bundles)
2. [Why Use Them](#why-use-them)
3. [Databricks Overview](#databricks-overview)
4. [Databricks CLI](#databricks-cli)
5. [Project Structure](#project-structure)
6. [Version Control Workflow](#version-control-workflow)
7. [Deploying to Production](#deploying-to-production)
8. [Git Folders Integration](#git-folders-integration)
9. [Deploying Delta Live Tables](#deploying-delta-live-tables)
10. [Destroying a Bundle](#destroying-a-bundle)
11. [End-to-End Workflow](#end-to-end-workflow)
12. [Best Practices](#best-practices)

---

## What Are Asset Bundles
Asset Bundles give a declarative, Infrastructure-as-Code approach to Databricks. You define resources in YAML and deploy them with the Databricks CLI, instead of creating them by hand in the UI.

They support:
- Version control
- CI/CD integration
- Multi-environment deployment
- Reproducible infrastructure
- Automated deployment

## Why Use Them

| Without bundles | With bundles |
|---|---|
| Notebook, job, pipeline and cluster created manually | Source code + YAML config + CLI deploy |
| Manual work and human error | Automated, repeatable deployment |
| No version control | Everything in Git |
| Hard to reproduce environments | Same config for Dev, Test and Prod |

Source Code → Bundle Config (YAML) → Databricks CLI → Deploy → Dev / Test / Prod

## Databricks Overview
Databricks is a cloud Lakehouse platform built on Apache Spark. It combines data engineering, data science, SQL analytics, machine learning and AI.

- **Workspace components:** Notebooks, Jobs, Delta Live Tables, SQL Warehouse, Repos and Clusters.
- **Lakehouse layers:** Data Sources → Bronze (raw) → Silver (cleansed) → Gold (business) → BI / ML / Analytics.

## Databricks CLI
The CLI lets you upload files, deploy bundles, create jobs, manage clusters, run pipelines and authenticate, all from scripts or CI.

**Workflow:** Install CLI → Authenticate → Configure workspace → Run commands → Deploy resources.

| Command | Purpose |
|---|---|
| `databricks auth login` | Authenticate to a workspace |
| `databricks bundle validate` | Check YAML syntax, missing resources and configuration errors |
| `databricks bundle deploy` | Deploy jobs, pipelines, workflows and other resources |
| `databricks bundle run` | Run a deployed resource |
| `databricks bundle destroy` | Remove deployed resources |


**Example `databricks.yml`:**
```yaml
bundle:
  name: sales_project

targets:
  dev:
    workspace:
      host: https://<your-workspace>.cloud.databricks.com
```

**Deployable resources:** jobs, Delta Live Tables, pipelines, clusters, SQL resources and notebooks.

## Version Control Workflow
Bundles live in a Git repository, which gives version history, collaboration, rollback, branch management and code review. It also tracks configuration, job, pipeline and cluster changes, plus deployment history.

Feature Branch → Commit → Push → Pull Request → Merge → Deploy

## Deploying to Production
Developer → Git Repository → CI Pipeline → Bundle Validation → Bundle Deployment → Production Workspace


```bash
databricks bundle validate   # 1. validate
databricks bundle deploy     # 2. deploy
databricks bundle run        # 3. run
```

## Git Folders Integration
Databricks Git Folders (Repos) link a Git repository, such as GitHub or Azure DevOps, directly into the workspace. Developers can clone, commit, pull, push and branch without leaving Databricks.
GitHub / Azure DevOps → Git Folder → Notebook Development → Asset Bundle → Deployment

Benefits: integrated development, source control, easy collaboration, CI/CD readiness and a single source of truth.

## Deploying Delta Live Tables
DLT pipelines can be deployed through bundles. The pipeline configuration includes the notebook, target schema, catalog, cluster and pipeline settings.

DLT Code → Asset Bundle → Validate → Deploy → Pipeline Created → Run Pipeline


Benefits: version-controlled pipelines, automated and repeatable deployments, easier testing and CI/CD support.

## Destroying a Bundle
```bash
databricks bundle destroy
```
This removes the resources the bundle created: jobs, pipelines, workflows, bundle-managed clusters and other managed resources. Use it to clean up development environments, remove test deployments, save cost or redeploy from scratch.

- Don't destroy production resources unless it is intended.
- Check the target environment before you run it.
- Keep configurations in Git so you can redeploy later.

## End-to-End Workflow
Write code
→ Create bundle (databricks.yml)
→ databricks bundle validate
→ Commit to Git
→ CI/CD pipeline
→ databricks bundle deploy
→ databricks bundle run
→ Monitor execution
→ databricks bundle destroy (optional)

## Best Practices
- Keep separate Dev, Test and Prod workspaces.
- Use Git branches and pull requests.
- Deploy through CI/CD.
- Never edit production manually.
- Use environment variables, and keep secrets out of YAML.
- Validate before every deploy.
