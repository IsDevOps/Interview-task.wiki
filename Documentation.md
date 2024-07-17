
# Flask App Deployment on GKE

This repository contains code to provision a GKE cluster and a Cloud SQL instance, deploy a simple Flask application using a Helm chart, and set up a GitHub Actions workflow for continuous deployment.

## Prerequisites

- [Google Cloud SDK](https://cloud.google.com/sdk/docs/install)
- [Terraform](https://www.terraform.io/downloads.html)
- [Docker](https://docs.docker.com/get-docker/)
- [Helm](https://helm.sh/docs/intro/install/)
- A Google Cloud project
- A GitHub repository

## Setup Instructions

### 1. Provisioning GKE Cluster and Cloud SQL Instance

1. Clone the repository:
    ```bash
    git clone <your-repo-url>
    cd <your-repo-directory>
    ```

2. Authenticate with Google Cloud:
    ```bash
    gcloud auth login
    gcloud config set project <your-gcp-project-id>
    ```

3. Edit the `terraform.tfvars` file with your project details.

4. Initialize and apply Terraform:
    ```bash
    terraform init
    terraform apply
    ```

### 2. Building and Pushing Docker Image

1. Build the Docker image:
    ```bash
    docker build -t <your-dockerhub-username>/flask-app:latest .
    ```

2. Push the Docker image:
    ```bash
    docker push <your-dockerhub-username>/flask-app:latest
    ```

### 3. Creating and Deploying Helm Chart

1. Create a Helm chart:
    ```bash
    helm create flask-app
    ```

2. Update `values.yaml` with your Docker image details.

3. Deploy the Helm chart to GKE:
    ```bash
    helm upgrade --install flask-app ./flask-app --namespace default
    ```

### 4. Setting up GitHub Actions

1. Create a GitHub Actions workflow file `.github/workflows/deploy.yml` with the provided content.

2. Add the required secrets to your GitHub repository:
    - `GCP_PROJECT_ID`
    - `GCP_SERVICE_KEY`
    - `GKE_CLUSTER_NAME`
    - `GCP_REGION`
    - `KUBECONFIG_CONTENT`
    - `GCS_BUCKET`

3. Push your code to GitHub:
    ```bash
    git add .
    git commit -m "Initial commit"
    git push origin main
    ```

## Deployment
If you want to use my state.tf file, terraform.tfvars, run ``./tscript.sh`` on the root directory
The GitHub Actions workflow will automatically deploy the Flask application to the GKE cluster whenever you push changes to the `master` branch.

## Helm Chart Details

The Helm chart is located in the `flask-app` directory. It contains the necessary templates and values to deploy the Flask application to the GKE cluster.

## Conclusion

By following these steps, you will have a production-ready setup for deploying a simple Flask application to a GKE cluster with a Cloud SQL database, along with continuous deployment via GitHub Actions.

