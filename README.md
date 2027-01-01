# Angular and .NET on Azure Kubernetes Service

A hello-world Angular page and .NET API, packaged as one container and deployed to AKS. The app is deliberately tiny: the project is about the infrastructure and the release pipeline.

## Architecture

```mermaid
flowchart LR
    push[Push to main] --> ci[Azure Pipelines<br/>build image]
    ci --> acr[(Azure Container Registry)]
    ci --> helm[Helm upgrade]
    helm --> aks
    acr --> aks
    subgraph aks[AKS cluster]
        lb[LoadBalancer service] --> pods[2 to 5 pods<br/>Angular + .NET API]
    end
    user([User]) -->|HTTP 80| lb
```

## Tools

| Job | Tool |
|---|---|
| Infrastructure | Terraform: resource group, one-node AKS cluster, `AcrPull` role for the cluster |
| Image | Multi-stage Dockerfile, Angular 21 and .NET 10 on Alpine, non-root user |
| Deployment | Helm chart with rolling updates, health probes, resource limits and autoscaling |
| CI/CD | Azure Pipelines: build, push, deploy, Helm rollback on failure |

Each build is tagged with its build ID, and that tag is what Helm deploys.

## Run locally

Needs Docker.

```bash
docker build -t angular-dotnet .
docker run --rm -p 8080:8080 angular-dotnet
```

Open http://localhost:8080.

## Deploy to Azure

This creates billable resources. You need the Azure CLI, Terraform, an Azure DevOps project and an existing container registry.

**1. Create the cluster**

```bash
az login
cd terraform
terraform init
terraform apply \
  -var acr_name=<your-registry> \
  -var acr_resource_group_name=<registry-resource-group>
```

**2. Point the project at your registry**

- `azure-pipelines.yml`: `containerRegistry` and `dockerRegistryServiceConnection`
- `angular-dotnet-chart/values.yaml`: `image.repository`

**3. Set up Azure DevOps**

Create a Docker registry service connection for your registry, and a Kubernetes service connection named `aks-service-connection` for the cluster. Then create a pipeline from `azure-pipelines.yml`. Pushes to `main` build and deploy.

When finished, run `terraform destroy` with the same variables.

## What I built and what came from others

I wrote the commits in this repository. The Angular and .NET projects and the Helm chart started from their tools' standard templates.

## Known limits

- HTTP only, with no TLS or ingress.
- One cluster node.
- No automated tests or security scans in the pipeline.
- The chart creates the namespace and the pipeline also passes `--create-namespace`, which may make the first install fail.
- Most chart templates have fixed values, so `values.yaml` only controls the image.
- Terraform state is local and holds the cluster's credentials and SSH key. Keep it private.
