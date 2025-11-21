# Google Cloud CLI (`gcloud`) Mastery for Tech Leads

This guide focuses on advanced usage, automation, and architectural management using the Google Cloud CLI. It goes beyond basic commands to cover configuration management, security, observability, and scripting.

## 1. Advanced Configuration Management
Tech leads often manage multiple environments (dev, staging, prod) across different projects.

### Configurations
Instead of constantly re-authenticating or setting project IDs, use named configurations.

```bash
# Create a new configuration
gcloud config configurations create work-dev
gcloud config set project my-dev-project
gcloud config set compute/region us-central1
gcloud config set core/account my-email@example.com

# List configurations
gcloud config configurations list

# Switch context instantly
gcloud config configurations activate work-prod
```

### Properties
Understand the hierarchy: Flag > Env Var > Config File.
- **Env Vars**: Useful for CI/CD (e.g., `CLOUDSDK_CORE_PROJECT=my-project`).

## 2. IAM & Security (The Critical Layer)
Managing permissions via CLI is faster and more auditable than the Console.

### Service Accounts (SA)
```bash
# Create SA
gcloud iam service-accounts create my-app-sa --display-name "App Service Account"

# Generate Key (Avoid if possible, use Workload Identity)
gcloud iam service-accounts keys create key.json --iam-account=my-app-sa@PROJECT_ID.iam.gserviceaccount.com

# Impersonation (Best Practice for local dev)
gcloud auth application-default login --impersonate-service-account=my-app-sa@PROJECT_ID.iam.gserviceaccount.com
```

### Policy Binding
```bash
# Grant a role to a user/SA
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="user:developer@example.com" \
    --role="roles/cloudrun.developer"
```

## 3. Automation & Scripting (JSON & Filtering)
For automation, never parse text output. Always use `--format=json` and `--filter`.

### Formatting
```bash
# Get JSON output
gcloud compute instances list --format="json"

# Get specific fields (CSV style)
gcloud compute instances list --format="csv(name, zone, status)"
```

### Filtering
Process data server-side before it reaches your machine.
```bash
# List only running instances in a specific zone
gcloud compute instances list --filter="status=RUNNING AND zone:us-central1-a"
```

### Example: Kill all preemptible instances
```bash
gcloud compute instances list --filter="scheduling.preemptible=true" --format="value(name, zone)" | while read name zone; do
  gcloud compute instances delete $name --zone=$zone --quiet
done
```

## 4. Compute & Serverless

### Cloud Run
The modern standard for containerized apps.
```bash
# Deploy from source (builds container automatically)
gcloud run deploy my-service --source . --region us-central1 --allow-unauthenticated

# Update traffic split (Canary deployments)
gcloud run services update-traffic my-service --to-latest=10 --to-tags candidate=90
```

### GKE (Kubernetes)
```bash
# Get credentials for kubectl
gcloud container clusters get-credentials my-cluster --region us-central1
```

## 5. Data & Storage

### Cloud Storage (`gcloud storage` vs `gsutil`)
Use `gcloud storage` (newer, faster) over `gsutil`.
```bash
# Parallel upload
gcloud storage cp -r ./local-dir gs://my-bucket/

# Make public (careful!)
gcloud storage buckets add-iam-policy-binding gs://my-bucket --member=allUsers --role=roles/storage.objectViewer
```

## 6. Observability

### Logging
Tail logs in real-time (like `tail -f`).
```bash
# Tail logs for a specific Cloud Run service
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=my-service" --limit=10 --format=json
```

## 7. Cheatsheet for Tech Leads

| Task | Command Pattern |
|------|----------------|
| **Switch Env** | `gcloud config configurations activate [NAME]` |
| **Login** | `gcloud auth login --update-adc` |
| **Docker Auth** | `gcloud auth configure-docker` |
| **List Projects** | `gcloud projects list --sort-by=projectId` |
| **SSH to VM** | `gcloud compute ssh [INSTANCE]` |
