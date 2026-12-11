# Solution Documentation

**Candidate Name**: Hamzy
**Chosen Path**: CI/CD & GitOps (Path 4)
**Time Spent**: Approximately 4 hours

## Summary

Implemented automated CI/CD pipelines using GitHub Actions to build,
scan, publish and deploy both applications to Kubernetes. Improved
the existing Helm charts with health probes, rolling updates, automatic
rollback configuration and Vault-based database secret management.

## Changes Made

### Change 1: Continuous Integration Pipeline

**What**: Created `.github/workflows/ci.yml` to automate application
builds, validation, vulnerability scanning and image publishing.

**Why**: The existing deployment process required manual builds
and used locally built Docker images with the `latest` tag.

**How**:
- Configured GitHub Actions with a self-hosted runner.
- Used a matrix strategy to build both applications.
- Added Helm lint and template validation.
- Built Docker images for both applications.
- Integrated Trivy for container vulnerability scanning.
- Published images to GitHub Container Registry (GHCR).
- Used Git commit SHA for image versioning.
- Restricted image publishing to non-PR runs on the main branch.

### Change 2: Continuous Deployment Pipeline

**What**: Created `.github/workflows/cd.yml` to automate application
deployments to Kubernetes.

**Why**: To remove manual deployment steps and ensure consistent
application deployments.

**How**:
- Configured CD to trigger after successful CI execution on main.
- Used the self-hosted runner to access the local Kubernetes cluster.
- Deployed both applications using Helm.
- Used the Git commit SHA to deploy the corresponding container images.
- Configured concurrency to prevent simultaneous deployments.
- Added deployment health validation and status reporting.

### Change 3: Helm Chart Improvements

**What**: Updated the Helm charts for API Service and Inventory Service.

**Why**: To improve application availability and deployment reliability.

**How**:
- Added configurable image pull secrets.
- Added HTTP readiness probes using existing application endpoints.
- Added TCP liveness probes.
- Configured rolling updates with `maxSurge: 1` and `maxUnavailable: 0`.
- Configured automatic Helm rollback on deployment failure.
- Maintained deployment configurations in Git.

### Change 4: Container Registry Authentication

**What**: Added `k8s/ghcr-secret.yaml` for GHCR authentication.

**Why**: Kubernetes requires authentication to pull images from
the private container registry.

**How**:
- Used `GITHUB_TOKEN` for publishing images during CI.
- Created a Kubernetes image pull secret named `ghcr-secret`.
- Configured Helm deployments to reference the secret.
- Kept actual registry credentials outside Git.

### Change 5: Vault Secret Integration

**What**: Integrated the existing HashiCorp Vault instance into
the CD pipeline.

**Why**: Database passwords were hardcoded in application Helm values.

**How**:
- Added `k8s/vault-db-credentials.yaml` to initialize database
  credentials in Vault.
- Configured CD to retrieve the database password from Vault.
- Synchronized the password into a Kubernetes Secret named
  `db-credentials`.
- Updated both Helm charts to consume the password using `secretKeyRef`.
- Removed hardcoded database passwords from application Helm values.
- Masked the retrieved password in pipeline logs.

## Design Decisions & Trade-offs

### Decision 1: CI/CD Platform

**Options considered**:
- Option A: GitHub Actions.
- Option B: A separate CI/CD platform such as Jenkins.

**Chosen approach**: GitHub Actions because it integrates directly
with the Git repository and container registry.

**Trade-offs**: Avoids maintaining a separate CI/CD server but
requires a self-hosted runner to access the local Kubernetes cluster.

### Decision 2: Deployment Strategy

**Options considered**:
- Option A: GitHub Actions with Helm.
- Option B: Dedicated GitOps tools such as Argo CD or Flux.

**Chosen approach**: GitHub Actions with Helm because the existing
applications already use Helm charts.

**Trade-offs**: Provides simple, automated, Git-driven deployments
without additional infrastructure. However, it does not provide
continuous GitOps reconciliation or drift correction.

### Decision 3: Container Image Versioning

**Options considered**:
- Option A: Use the `latest` image tag.
- Option B: Use Git commit SHA as the image tag.

**Chosen approach**: Git commit SHA tagging for better version
tracking and deployment traceability.

**Trade-offs**: Makes deployments and rollbacks easier to track
but requires image retention management over time.

### Decision 4: Application Health Checks

**Options considered**:
- Option A: Create dedicated application health endpoints.
- Option B: Use existing HTTP endpoints and TCP probes.

**Chosen approach**: Used existing HTTP endpoints for readiness
and TCP probes for liveness.

**Trade-offs**: Provides basic application health validation
without modifying application source code.

### Decision 5: Vault Secret Management

**Options considered**:
- Option A: Retrieve secrets during CD and synchronize them
  into Kubernetes Secrets.
- Option B: Integrate Vault directly with application pods.

**Chosen approach**: Pipeline-based secret synchronization using
the existing Vault instance.

**Trade-offs**: Requires minimal infrastructure changes. However,
secret rotation requires restarting application containers.

### Decision 6: Vulnerability Scanning

**Options considered**:
- Option A: Fail the pipeline when vulnerabilities are detected.
- Option B: Report vulnerabilities without failing the pipeline.

**Chosen approach**: Trivy scanning in report-only mode because
the existing base images contain known vulnerabilities.

**Trade-offs**: Provides vulnerability visibility without blocking
deployment. Vulnerabilities should be addressed before enforcing
a security gate.

## Verification Steps

The following steps assume the existing Kubernetes cluster,
self-hosted runner, GHCR image pull secret and Vault database
credentials are already configured.

### Step 1: Validate Helm Charts

```bash
helm lint charts/api-service --strict
helm lint charts/inventory-service --strict

helm template api-service charts/api-service
helm template inventory-service charts/inventory-service
```

Expected output:

```
1 chart(s) linted, 0 chart(s) failed
```

Both charts should render successfully.

### Step 2: Verify CI/CD Execution

Push committed changes to the main branch:

```bash
git push origin main
```

Expected results in GitHub Actions:

- CI - Build and Publish: Successful
- CD - Deploy Applications: Successful

Both application images should be published to GHCR using
the Git commit SHA.

### Step 3: Verify Application Deployments

```bash
kubectl get deployments,pods -n interview-test

kubectl rollout status deployment/api-service -n interview-test

kubectl rollout status deployment/inventory-service -n interview-test
```

Expected output:

```
NAME                 READY   UP-TO-DATE   AVAILABLE
api-service          2/2     2            2
inventory-service    1/1     1            1

deployment "api-service" successfully rolled out
deployment "inventory-service" successfully rolled out
```

All application pods should be running and ready.

### Step 4: Verify Vault Integration

```bash
kubectl exec -n interview-test vault-0 -- \
  env VAULT_TOKEN=root vault kv get \
  -field=password secret/db-credentials \
  >/dev/null && echo "Vault secret accessible"

kubectl get secret db-credentials -n interview-test
```

Expected output:

```
Vault secret accessible

NAME             TYPE     DATA
db-credentials   Opaque   1
```

Verify that both applications reference the Kubernetes Secret:

```bash
for service in api-service inventory-service; do
  kubectl get deployment "$service" -n interview-test \
    -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="DB_PASSWORD")].valueFrom.secretKeyRef}'
  echo
done
```

Expected output for both applications:

```json
{"key":"DB_PASSWORD","name":"db-credentials"}
```

### Step 5: Verify Application Logs

```bash
kubectl logs deployment/api-service -n interview-test

kubectl logs deployment/inventory-service -n interview-test
```

Expected output:

```
API Service starting on port 8080
Inventory Service starting on port 8081
```

### Step 6: Verify Helm Deployment Status

```bash
helm list -n interview-test
```

Output from the verified deployment:

```
NAME                 REVISION   STATUS
api-service          3          deployed
inventory-service    3          deployed
postgres             1          deployed
vault                1          deployed
```

Both applications were successfully deployed with all replicas
ready and zero container restarts.

The existing PostgreSQL and Vault deployments remained unchanged.

### Rollback Procedure

Automatic rollback is configured using the following Helm options:

```bash
--rollback-on-failure
--wait
--timeout 300s
```

A manual rollback can also be performed using:

```bash
helm history api-service -n interview-test

helm rollback api-service <revision> -n interview-test
```

Successful application rollouts were verified. An intentional
deployment failure and automatic rollback test were not performed.

## Production Considerations

Things to consider before running this in production:

- Replace Vault root-token authentication with least-privilege
  authentication.
- Configure persistent Vault storage.
- Use separate CI and CD runners with restricted permissions.
- Enforce vulnerability scanning as a security gate.
- Configure deployment approvals and branch protection.
- Enable Kubernetes Secret encryption at rest.
- Configure container image retention policies.

## Future Improvements

Given more time, I would:

1. Add automated application and integration tests to CI.
2. Introduce Argo CD or Flux for continuous GitOps reconciliation.
3. Implement automated secret rotation.
4. Add automated deployment failure and rollback testing.
5. Add deployment notifications and pipeline monitoring.

## Questions & Assumptions

- The existing Kubernetes infrastructure, PostgreSQL and Vault
  deployments are managed separately.
- The local Kubernetes cluster and self-hosted runner must be
  available during pipeline execution.
- GHCR credentials and Vault database credentials must be
  initialized before application deployment.
- Vault root-token authentication is acceptable for the sandbox
  environment only.
- Helm rollback is managed independently for each application.
- No application source code or Terraform configuration was modified.
- Application-level automated tests were not implemented.
  CI validation currently covers Helm configuration, container
  builds and vulnerability scanning.
- Trivy scanning is configured in report-only mode.
- Production deployment approvals, vulnerability policies and
  secret rotation requirements should be confirmed with stakeholders.

## AI Usage Disclosure

ChatGPT was used to assist with CI/CD pipeline configuration,
Helm chart improvements, Vault integration, troubleshooting
and documentation.

The changes were implemented in the local environment.
Successful CI/CD execution, application deployments, health
validation and Vault integration were verified using GitHub
Actions, Kubernetes and Helm command outputs.