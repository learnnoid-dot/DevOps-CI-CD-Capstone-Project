# DevOps CI/CD Capstone Project

## Project Overview
This project implements a complete Continuous Integration and Continuous Deployment (CI/CD) pipeline for a containerized microservice application deployed on **Red Hat OpenShift**. It combines **GitHub Actions** for automated pull-request and push validation with **Tekton Pipelines** on OpenShift for automated building, testing, and cluster deployment.

## Architecture & CI/CD Workflow

1. **Continuous Integration (GitHub Actions - `.github/workflows/workflow.yml`)**
   - Checks out repository code and configures the runtime environment.
   - Runs static code analysis (`flake8` / `ESLint`) to enforce code quality standards.
   - Executes automated unit tests (`nosetests` / `Jest`) with code coverage reporting.

2. **Continuous Deployment (OpenShift Pipelines / Tekton - `.tekton/`)**
   - **`cleanup`**: Clears old workspace artifacts from the PersistentVolumeClaim (`skills-network-learner-pvc`).
   - **`git-clone`**: Clones the latest source code from the GitHub repository into the shared workspace.
   - **`flake8` / `eslint`**: Validates code style and syntax inside the cluster pipeline.
   - **`nose` / `jest`**: Runs the full unit test suite before image creation.
   - **`buildah`**: Builds the application container image and pushes it to the OpenShift internal image registry.
   - **`openshift-client` (`deploy`)**: Deploys the updated image and manifests to the OpenShift cluster, serving the application on port `8000`.

## Repository Structure

```text
├── .github/
│   └── workflows/
│       └── workflow.yml      # GitHub Actions CI workflow (Lint + Unit Tests)
├── .tekton/
│   ├── tasks.yml             # Custom Tekton tasks (cleanup, nose/jest)
│   └── pipeline.yml          # End-to-end OpenShift Tekton pipeline definition
├── service/                  # Application source code
├── tests/                    # Automated unit test suite
├── requirements.txt          # Project dependencies
└── README.md                 # Project name and documentation
```

## Running Locally & Verifying Deployment

```bash
# Run linting
flake8 --count --select=E9,F63,F7,F82 --show-source --statistics

# Run unit tests
nosetests -v --with-coverage --cover-erase --cover-package=service

# Check OpenShift deployment logs
oc logs deployment/<your-app-name>
```