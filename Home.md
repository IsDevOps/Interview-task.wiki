Prerequisites
    • Google Cloud Platform account with billing enabled.
    • Google Cloud SDK (gcloud) installed and authenticated.
    • Terraform installed.
    • Docker installed and a Docker Hub account.
    • GitHub repository with access to GitHub Actions.
Step 1: Write Terraform Code to Provision GKE Cluster and Cloud SQL
Create a directory for the Terraform configuration and create the following files.
    • Maint.tf
    • variables.tf
    • terraform.tfvars
      
Initialize and Apply Terraform
    • terraform init 
    • terraform apply
Step 2: Write a Simple Flask Application and Create a Helm Chart
Flask Application
Create a directory for the Flask application and add the following files.
    • app.py
    • requirement.txt
    • Dockerfile
Build and push the Docker image to Docker Hub.
    • docker build -t  your-dockerhub-username/flaskapp:latest . 
    • docker push <your-dockerhub-username>/flaskapp:latest
      
2.2. Helm Chart
Create a Helm chart for your application.
    • Chart.yaml
    • values.yaml
    • templates/deployment.yaml
    • templates/service.yaml

Step 3: Create a GitHub Action for Deployment
.github/workflows/deploy.yml

Final Configuration and Execution
Terraform Deployment
    • Run terraform init
    • Run terraform apply
Docker Build and Helm Deployment
Build and push the Docker image manually (for the first time):
    • docker build -t <your-dockerhub-username>/flaskapp:latest .
    • docker push <your-dockerhub-username>/flaskapp:latest
Deploy using Helm:
    • helm upgrade --install flaskapp ./helm-chart --set image.repository=<your-dockerhub-username>/flaskapp --set image.tag=latest

Note: my state file and my terraform is stored on the google bucket and every other sensitive credentials.