# Launchpad

## Self-Hosted Developer Platform

### Project Description, Architecture and Technical Specification

| Document information | Details |
|---|---|
| **Project name** | Launchpad |
| **Document version** | 1.0 |
| **Status** | Approved project specification |
| **Project type** | Full-stack Software Engineering, Platform Engineering and DevSecOps |
| **Hosting model** | Single-machine, self-hosted |
| **Development environment** | Ubuntu on Windows Subsystem for Linux (WSL2) |
| **Container orchestration** | Single-node k3s |
| **Development approach** | Iterative, beginning with a Minimum Viable Product (MVP) |
| **Primary languages** | TypeScript, JavaScript, Go, YAML |
| **Infrastructure automation** | Ansible and Helm |
| **Primary security technologies** | Keycloak, Smallstep step-ca, Docker Distribution, Kyverno, Trivy and Cosign |

---

# 1. Executive Summary

Launchpad is a self-hosted Internal Developer Platform (IDP) designed to simplify the deployment, management and monitoring of containerised applications running on Kubernetes.

The platform provides developers with a centralised web interface through which they can deploy applications, manage deployments, inspect application health and access operational information without directly interacting with Kubernetes.

Launchpad will incorporate security controls throughout the application lifecycle, including:

- Centralised authentication using Keycloak.
- Role-based authorisation.
- Automated TLS certificate issuance using Smallstep step-ca.
- Private container image storage using Docker Distribution.
- Container image vulnerability scanning using Trivy.
- Cryptographic image signing using Cosign.
- Kubernetes admission policy enforcement using Kyverno.
- Infrastructure provisioning and configuration using Ansible.

Application deployment operations will be delegated to a dedicated Kubernetes controller.

The controller will reconcile custom Kubernetes resources representing applications and manage the corresponding Deployments, Services, Ingress resources and application status.

The entire platform will run locally within an Ubuntu WSL2 environment on a single Windows machine.

Launchpad is intended primarily as a software engineering and platform engineering learning project.

**Production-grade high availability, disaster recovery and multi-node infrastructure are explicitly outside the project's scope.**

Nevertheless, the application will implement meaningful security controls and follow established engineering practices wherever practical.

---

# 2. Project Objectives

## 2.1 Primary Objective

Develop a secure, self-hosted platform that enables authenticated developers to deploy and manage containerised applications on Kubernetes through a web interface.

The platform should abstract common infrastructure operations while retaining appropriate security controls and operational visibility.

## 2.2 Supporting Objectives

### 2.2.1 Application Development

Develop a full-stack application using React, TypeScript, NestJS and PostgreSQL.

The application will demonstrate:

- REST API development.
- Database modelling.
- Authentication and authorisation.
- Asynchronous operations.
- Integration with external systems.
- Error handling.
- Automated testing.

### 2.2.2 Kubernetes Engineering

Develop practical experience with:

- Kubernetes resource management.
- Custom Resource Definitions.
- Kubernetes controllers.
- Reconciliation loops.
- Deployments and Services.
- Ingress routing.
- Persistent storage.
- Kubernetes RBAC.
- Admission controllers.

### 2.2.3 Identity and Access Management

Implement centralised authentication using Keycloak.

Develop experience with:

- OpenID Connect.
- OAuth 2.0.
- Access tokens.
- Role-based access control.
- Session management.
- Service identities.

### 2.2.4 Public Key Infrastructure

Implement a private certificate authority using Smallstep step-ca.

Develop experience with:

- X.509 certificates.
- Certificate authorities.
- TLS.
- Certificate trust chains.
- Automated certificate issuance.
- Certificate renewal.
- Mutual TLS.

### 2.2.5 Software Supply Chain Security

Develop a controlled container image publication and deployment workflow.

This will include:

- Private container registries.
- Vulnerability scanning.
- Image approval.
- Cryptographic signing.
- Image provenance.
- Kubernetes admission policies.

### 2.2.6 Infrastructure Automation

Use Ansible to automate infrastructure installation and configuration.

The environment should be reproducible through documented commands and configuration files.

---

# 3. Project Scope

## 3.1 In Scope

Launchpad will provide:

1. User authentication.
2. Role-based authorisation.
3. Team management.
4. Application registration.
5. Container image management.
6. Application deployment.
7. Deployment status monitoring.
8. Application deletion.
9. Private container image storage.
10. Automated TLS certificate management.
11. Kubernetes admission policy enforcement.
12. Container image vulnerability scanning.
13. Container image signing.
14. Image approval workflows.
15. Audit logging.
16. Infrastructure automation.

Not all functionality will be included in the initial MVP.

## 3.2 Out of Scope

The following are explicitly excluded from the initial project:

- Production-grade high availability.
- Multi-node Kubernetes clusters.
- Multi-cluster management.
- Production disaster recovery.
- Certificate authority recovery following cluster loss.
- External cloud hosting.
- Enterprise identity federation.
- Hardware security modules.
- Production-grade secrets management.
- Commercial support requirements.
- Strict service-level availability guarantees.

These exclusions are intentional.

The project is designed to provide substantial engineering experience without the operational complexity of a production platform.

---

# 4. Confirmed Architectural Decisions

The following decisions have been agreed and form the architectural baseline.

| ID | Decision | Status |
|---|---|---|
| ADR-001 | Run single-node k3s inside Ubuntu WSL2 | Approved |
| ADR-002 | Deploy Smallstep step-ca inside Kubernetes | Approved |
| ADR-003 | Delegate application deployment to a dedicated Kubernetes controller | Approved |
| ADR-004 | Host Docker Distribution inside Kubernetes | Approved |
| ADR-005 | Use basic authentication over HTTPS for the initial container registry | Approved |
| ADR-006 | Coordinate image approval through NestJS, with scanning and signing performed by Kubernetes Jobs | Adopted design |
| ADR-007 | Develop and host the platform primarily within WSL | Approved |
| ADR-008 | Helm Installation and Management will be managed through Ansible | Approved |

## 4.1 ADR-001: Kubernetes Hosting

**Decision:** Launchpad will run on a single-node k3s cluster installed inside Ubuntu WSL2.

### Rationale

- Avoids additional hardware.
- Avoids cloud hosting costs.
- Provides a Linux-based development environment.
- Supports local Kubernetes development.
- Allows the entire platform to run on one machine.

### Consequences

The platform will not provide high availability.

Stopping WSL or shutting down the Windows host will make the platform unavailable.

This is acceptable for the intended use case.

## 4.2 ADR-002: Certificate Authority Placement

**Decision:** Smallstep step-ca will run inside Kubernetes.

### Rationale

- Simplifies deployment.
- Allows the CA to be managed alongside other infrastructure components.
- Provides practical experience deploying PKI services on Kubernetes.

### Consequences

The certificate authority will depend on the Kubernetes cluster.

No special provision will be made for recovering the CA following complete cluster failure.

The CA will use persistent storage during normal operation.

The root CA private key should remain protected and separate from the online issuing service.

## 4.3 ADR-003: Deployment Controller

**Decision:** Application deployment operations will be delegated to a dedicated Kubernetes controller.

### Rationale

This separates application business logic from Kubernetes resource reconciliation.

The controller will be responsible for maintaining the desired state of deployed applications.

### Consequences

A dedicated controller must be developed and maintained.

The project will introduce Kubernetes Custom Resource Definitions and reconciliation logic.

## 4.4 ADR-004: Private Container Registry

**Decision:** Docker Distribution will run inside the Kubernetes cluster.

### Rationale

- Simplifies infrastructure.
- Avoids external hosting.
- Provides experience operating a private OCI registry.
- Supports the project's container security objectives.

### Consequences

Registry availability will depend on cluster availability.

Registry data will use persistent storage.

No production-grade registry disaster recovery is required.

## 4.5 ADR-005: Registry Authentication

**Decision:** The initial registry will use basic authentication over HTTPS.

### Rationale

- Straightforward to implement.
- Appropriate for the project's initial scope.
- Allows registry authentication to be introduced without developing a custom token service.

### Consequences

Advanced repository-level authorisation will not initially be available.

Keycloak-backed registry authorisation may be introduced later.

## 4.6 ADR-006: Image Approval and Signing

**Decision:** The NestJS backend will coordinate image approval.

Scanning and signing will be performed by trusted Kubernetes Jobs.

### Rationale

- Avoids introducing another permanently running microservice.
- Separates approval logic from deployment operations.
- Allows scanning and signing workloads to execute independently.
- Provides a clear path towards automated software supply chain security.

### Consequences

The backend will manage image approval states.

Kubernetes Jobs will execute Trivy and Cosign.

PostgreSQL will store image metadata, scan results and approval decisions.

Kyverno will independently verify deployment security requirements.

## 4.7 ADR-007: Development Environment

**Decision:** Development and hosting will take place primarily within Ubuntu WSL2.

### Rationale

- Provides a native Linux environment.
- Integrates with VS Code on Windows.
- Avoids maintaining separate virtual machines.
- Keeps the development environment consistent with Linux-based deployment targets.

### Consequences

The project must account for WSL networking, filesystem behaviour and resource allocation.

## 4.8 ADR-008: Helm Installation and Management

**Decision:** Helm will be installed as a version-pinned, verified binary through the Ansible development role.

The kubernetes.core.helm module will be used to manage Helm releases within Kubernetes.

### Rationale:

- Reproducible development environments.
- Explicit version management.
- Verified software downloads.
- Declarative infrastructure configuration.
- Reusable automation across project phases.
- Reduced reliance on shell commands.

### Consequences:

- The development role must manage Helm installation and upgrades.
- The kubernetes.core collection becomes a project dependency.
- The Helm CLI must be available before Kubernetes deployment playbooks execute.
- The project must maintain compatible versions of Helm, Ansible and the Kubernetes collection.

---

# 5. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React + TypeScript | Web interface |
| Backend | Node.js + NestJS | REST API and business logic |
| Deployment Controller | Go | Kubernetes reconciliation |
| Application Database | PostgreSQL | Platform metadata |
| Identity Provider | Keycloak | Authentication and identity |
| Identity Database | PostgreSQL | Keycloak persistence |
| Containerisation | Docker | Container image builds |
| Kubernetes | k3s | Container orchestration |
| Infrastructure Automation | Ansible | Installation and configuration |
| Kubernetes Packaging | Helm | Component deployment |
| Certificate Authority | Smallstep step-ca | Private PKI |
| Certificate Management | cert-manager | Certificate issuance and renewal |
| Ingress Controller | Traefik | Application routing |
| Container Registry | Docker Distribution Registry 3 | Private image storage |
| Admission Control | Kyverno | Deployment policy enforcement |
| Vulnerability Scanning | Trivy | Image security analysis |
| Image Signing | Cosign | Image integrity and provenance |
| Monitoring | Prometheus | Metrics |
| Dashboards | Grafana | Operational visibility |
| Logging | Loki | Centralised logs |
| CI/CD | GitHub Actions | Automated builds and testing |

## 5.1 Backend Framework

NestJS will be used to implement the application API.

Its responsibilities include:

- Authentication integration.
- Authorisation.
- Application management.
- Team management.
- Image metadata.
- Image approval workflows.
- Audit logging.
- Communication with Kubernetes.

## 5.2 Deployment Controller Language

The dedicated Kubernetes controller will be implemented in Go.

Go is selected because of its strong Kubernetes ecosystem and suitability for controller development.

The controller may use Kubebuilder and controller-runtime.

This introduces an additional programming language but provides valuable experience with Kubernetes-native development.

---

# 6. System Architecture

## 6.1 Architectural Layers

Launchpad will consist of five principal layers.

### Presentation Layer

The React frontend provides:

- Login and logout.
- Application dashboards.
- Deployment forms.
- Team management.
- Image management.
- Operational status displays.

### Application Layer

The NestJS backend provides:

- REST API.
- Authentication validation.
- Authorisation.
- Application metadata management.
- Image approval coordination.
- Audit logging.

### Kubernetes Control Layer

The dedicated deployment controller provides:

- Application reconciliation.
- Deployment creation.
- Service creation.
- Ingress configuration.
- Deployment status monitoring.
- Resource cleanup.

### Security Layer

Security services include:

- Keycloak.
- step-ca.
- cert-manager.
- Kyverno.
- Trivy.
- Cosign.

### Infrastructure Layer

The infrastructure layer includes:

- k3s.
- Traefik.
- Docker Distribution.
- PostgreSQL.
- Persistent storage.
- Monitoring services.

## 6.2 Application Deployment Workflow

The intended workflow is:

1. A user authenticates through Keycloak.
2. The user submits an application deployment request.
3. NestJS validates the user's permissions.
4. NestJS validates the application configuration.
5. NestJS creates or updates a `LaunchpadApplication` custom resource.
6. The deployment controller observes the resource.
7. The controller reconciles the desired state.
8. Kubernetes admission policies evaluate the generated resources.
9. Kubernetes retrieves the image from the private registry.
10. The application starts.
11. The controller updates deployment status.
12. Launchpad displays the result.

## 6.3 Kubernetes Namespaces

| Namespace | Purpose |
|---|---|
| `launchpad-system` | Frontend, backend and application database |
| `launchpad-controller` | Deployment controller |
| `identity` | Keycloak |
| `pki` | step-ca |
| `cert-manager` | Certificate management |
| `registry` | Docker Distribution |
| `kyverno` | Admission policies |
| `monitoring` | Monitoring and logging |
| `team-*` | Developer applications |

Namespaces will provide logical separation and support Kubernetes RBAC and network policy enforcement.

---

# 7. Kubernetes Deployment Controller

## 7.1 Purpose

The deployment controller will manage the lifecycle of applications deployed through Launchpad.

Rather than directly creating Kubernetes Deployments, the NestJS backend will create custom resources describing the desired application state.

The controller will reconcile these resources into Kubernetes objects.

## 7.2 Custom Resource Definition

A proposed resource is:

`LaunchpadApplication`

Example:

```yaml
apiVersion: platform.launchpad.dev/v1alpha1
kind: LaunchpadApplication
metadata:
  name: my-api
  namespace: team-alpha
spec:
  image: registry.launchpad.internal/team-alpha/my-api@sha256:<digest>
  replicas: 1
  port: 3000
```

The digest placeholder represents the SHA-256 digest of the approved image.

## 7.3 Controller Responsibilities

The controller will:

1. Watch `LaunchpadApplication` resources.
2. Validate supported configurations.
3. Create or update Deployments.
4. Create or update Services.
5. Configure Ingress resources.
6. Integrate with certificate management.
7. Monitor deployment status.
8. Update custom resource status.
9. Remove managed resources when applications are deleted.

## 7.4 Reconciliation

The controller will use a reconciliation loop.

Its responsibility is to compare the desired state with the actual Kubernetes state and perform the necessary operations to bring them into alignment.

For example:

If a `LaunchpadApplication` specifies three replicas but only two are running, Kubernetes' Deployment controller handles Pod replacement, while the Launchpad controller reports the resulting application status.

The Launchpad controller should not duplicate functionality already provided by native Kubernetes controllers.

## 7.5 Controller Security

The controller will use a dedicated Kubernetes service account.

Permissions will be restricted to the resource types and namespaces required for deployment management.

The controller will not have unrestricted cluster administrator privileges.

The controller will not approve or sign container images.

Image security requirements will be enforced independently through Kyverno.

---

# 8. Authentication and Authorisation

## 8.1 Keycloak Integration

Keycloak will act as the central identity provider.

Launchpad will use OpenID Connect for authentication.

The application will not store user passwords.

## 8.2 Authentication Flow

1. User opens Launchpad.
2. User is redirected to Keycloak.
3. User authenticates.
4. Keycloak issues an authorisation code.
5. Launchpad completes the OIDC flow.
6. The application establishes an authenticated session.
7. The user accesses authorised functionality.

The preferred approach is Authorization Code Flow with PKCE.

A backend-for-frontend approach is recommended to keep access tokens out of browser-accessible storage.

## 8.3 User Roles

| Role | Permissions |
|---|---|
| Platform Administrator | Full platform management |
| Team Administrator | Manage team applications and membership |
| Developer | Deploy and manage authorised applications |
| Viewer | Read-only access to authorised resources |

## 8.4 Authorisation Requirements

The backend must verify:

- User authentication.
- Platform role.
- Team membership.
- Resource ownership.
- Permission to perform the requested operation.

Users must not be able to access another team's applications simply by modifying API request parameters.

---

# 9. Certificate Management and PKI

## 9.1 Certificate Authority

Smallstep step-ca will provide the private certificate authority.

It will run inside Kubernetes in the `pki` namespace.

## 9.2 Certificate Consumers

Certificates will be issued for:

- Launchpad frontend.
- Launchpad API.
- Keycloak.
- Docker Distribution.
- Deployed applications.
- Selected internal services.

## 9.3 Certificate Automation

cert-manager will automate certificate issuance and renewal.

The preferred integration will use an ACME provisioner configured in step-ca.

## 9.4 Certificate Lifecycle

1. A workload requires a certificate.
2. cert-manager processes the certificate request.
3. step-ca validates the request.
4. step-ca issues the certificate.
5. cert-manager stores the certificate in a Kubernetes Secret.
6. The relevant workload uses the certificate.
7. cert-manager renews it before expiry.

## 9.5 Trust Distribution

The private root CA certificate must be trusted by relevant clients.

These include:

- Browsers accessing Launchpad.
- Developer tooling.
- Kubernetes container runtimes.
- Services communicating with internal HTTPS endpoints.

The trust configuration will be automated where practical using Ansible.

## 9.6 Mutual TLS

Mutual TLS will be considered an advanced enhancement.

Potential applications include:

- Internal service authentication.
- Deployment controller communication.
- Monitoring agents.

mTLS is not required for the MVP.

---

# 10. Private Container Registry

## 10.1 Purpose

Launchpad will operate a private OCI-compatible container registry using Docker Distribution Registry 3.

The registry will provide controlled storage and distribution of container images.

The proposed endpoint is:

`registry.launchpad.internal`

## 10.2 Deployment

Docker Distribution will run in the `registry` namespace.

It will use:

- Persistent storage.
- HTTPS.
- Basic authentication.
- Restricted network access.
- Kubernetes-managed configuration.

## 10.3 Registry Authentication

The initial implementation will use basic authentication over TLS.

Developers will authenticate before pushing images.

Kubernetes will use registry credentials to retrieve private images.

These credentials will be managed using Kubernetes Secrets.

## 10.4 Registry Authorisation

The initial registry implementation will not provide sophisticated repository-level authorisation.

The MVP will use a limited set of trusted registry credentials.

Advanced repository-level permissions may be introduced through a token authentication service.

Keycloak integration is a potential future enhancement.

## 10.5 Registry Storage

Images will be stored on a Kubernetes PersistentVolume.

For the single-node development environment, local persistent storage is sufficient.

The registry will not provide high availability.

## 10.6 Registry Lifecycle Management

Future functionality may include:

- Image retention.
- Repository quotas.
- Automated garbage collection.
- Image deletion.
- Image replication.
- Storage monitoring.

---

# 11. Software Supply Chain Security

## 11.1 Security Objective

Launchpad will establish a controlled software supply chain.

The objective is to ensure that deployed container images:

1. Originate from an approved registry.
2. Have undergone appropriate security checks.
3. Have been explicitly approved.
4. Possess valid cryptographic signatures.
5. Are referenced using immutable digests.

The full workflow will be implemented after the MVP.

## 11.2 Image Publication

A developer builds a container image and pushes it to the private registry.

Example:

`registry.launchpad.internal/team-alpha/my-api:v1.0`

At this stage, the image is not automatically approved for deployment.

## 11.3 Vulnerability Scanning

Trivy will scan container images for known vulnerabilities.

Scanning will be executed using Kubernetes Jobs.

The NestJS backend will coordinate scan requests and store results.

### Proposed Security Policy

| Severity | Default Action |
|---|---|
| Critical | Reject |
| High | Reject |
| Medium | Permit |
| Low | Permit |

The policy will initially support automatic decisions.

Manual exceptions may be introduced later.

## 11.4 Image Approval

Images satisfying the configured vulnerability policy will be automatically approved.

Approval metadata will be stored in PostgreSQL.

Proposed image states include:

- Pending Scan
- Scanning
- Awaiting Approval
- Approved
- Rejected
- Revoked

The initial automated workflow may transition directly from scanning to approval or rejection.

## 11.5 Image Signing

Approved images will be signed using Cosign.

Signing will be performed by a trusted Kubernetes Job.

The signing process will use a protected signing identity.

Developers will not have direct access to Launchpad's trusted signing credentials.

## 11.6 Image Signature Verification

Kyverno will verify image signatures during Kubernetes admission.

Deployments will be rejected if:

- The image lacks a valid signature.
- The signature does not match an approved signing identity.
- The image originates from an unauthorised registry.
- The image reference violates the digest requirement.

## 11.7 Image Digests

Deployments will reference immutable image digests.

Example:

`registry.launchpad.internal/team-alpha/my-api@sha256:<digest>`

This prevents a mutable image tag from silently changing the image deployed by Kubernetes.

## 11.8 Image Approval Architecture

The workflow will be coordinated through existing components.

| Component | Responsibility |
|---|---|
| NestJS backend | Coordinate approval workflow |
| PostgreSQL | Store approval metadata |
| Kubernetes Jobs | Execute scanning and signing |
| Trivy | Scan images |
| Cosign | Sign approved images |
| Docker Distribution | Store images and signatures |
| Kyverno | Enforce deployment policies |

A separate permanently running image approval microservice is not required.

---

# 12. Kubernetes Security Policies

## 12.1 Kyverno

Kyverno will provide Kubernetes admission policy enforcement.

It will operate independently of Launchpad's application backend.

## 12.2 Approved Registry Policy

Developer workloads must use images from the private registry.

For example:

**Approved:**

`registry.launchpad.internal/team-alpha/my-api:v1.0`

**Rejected:**

`docker.io/example/my-api:v1.0`

The initial policy will focus on registry restrictions.

## 12.3 Advanced Image Policies

Later policies will require:

- Immutable image digests.
- Valid Cosign signatures.
- Approved signing identities.
- Compliance with image approval requirements.

## 12.4 Workload Security

Additional policies will restrict:

- Privileged containers.
- Host networking.
- Host filesystem mounts.
- Excessive Linux capabilities.
- Unnecessary root execution.
- Unsupported security contexts.

Resource requests and limits will also be required.

## 12.5 Policy Scope

Developer namespaces will be subject to Launchpad's application security policies.

Infrastructure namespaces will use separately defined policies.

This prevents restrictive developer policies from unintentionally blocking essential platform components.

---

# 13. Image Approval and Signing Architecture

## 13.1 Overview

The image approval workflow will be coordinated by NestJS.

Scanning and signing will execute as Kubernetes Jobs.

## 13.2 Workflow

### Step 1: Publication

A developer pushes an image to Docker Distribution.

### Step 2: Scan Request

The developer requests a scan through Launchpad, or an automated process initiates scanning.

### Step 3: Scan Execution

NestJS creates a Kubernetes Job running Trivy.

### Step 4: Result Processing

The scan results are collected and evaluated against the configured security policy.

### Step 5: Approval

If the image satisfies the policy, its status becomes Approved.

Otherwise, its status becomes Rejected.

### Step 6: Signing

A trusted Kubernetes Job signs the approved image digest using Cosign.

### Step 7: Deployment

The developer requests deployment of the approved image.

### Step 8: Admission Verification

Kyverno verifies the registry, digest and signature requirements.

### Step 9: Execution

Kubernetes deploys the application.

## 13.3 Separation of Responsibilities

The NestJS backend manages approval decisions.

The deployment controller manages Kubernetes application resources.

Kyverno independently enforces deployment security.

This separation reduces the risk of a single component bypassing the entire approval process.

---

# 14. Application Data Model

The application database will use PostgreSQL.

## 14.1 Core Entities

| Entity | Description |
|---|---|
| UserProfile | Application profile linked to Keycloak |
| Team | Development team |
| TeamMembership | User membership and role |
| Application | Registered application |
| Deployment | Deployment revision |
| Environment | Logical deployment environment |
| ContainerImage | Container image metadata |
| ImageScan | Vulnerability scan results |
| ImageApproval | Image approval decision |
| AuditEvent | Security and operational event |

## 14.2 Relationships

- Users may belong to multiple teams.
- Teams may contain multiple users.
- Teams may own multiple applications.
- Applications may have multiple deployment revisions.
- Deployments reference specific image digests.
- Images may have multiple scan records.
- Images may have approval records.
- Audit events reference users, services and affected resources.

## 14.3 Identity Data

Keycloak will remain authoritative for authentication identity.

PostgreSQL will store Launchpad-specific metadata and relationships.

Passwords will not be stored in the Launchpad application database.

---

# 15. REST API

The NestJS backend will expose a REST API.

## 15.1 User and Team Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/me` | Retrieve authenticated user |
| GET | `/api/teams` | List accessible teams |
| POST | `/api/teams` | Create team |
| GET | `/api/teams/:id` | Retrieve team |
| POST | `/api/teams/:id/members` | Add team member |

## 15.2 Application Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/applications` | List applications |
| POST | `/api/applications` | Register application |
| GET | `/api/applications/:id` | Retrieve application |
| DELETE | `/api/applications/:id` | Delete application |
| POST | `/api/applications/:id/deployments` | Deploy application |
| GET | `/api/applications/:id/deployments` | Deployment history |
| GET | `/api/applications/:id/logs` | Application logs |

## 15.3 Image Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/images` | List registered images |
| GET | `/api/images/:id` | Retrieve image metadata |
| POST | `/api/images/:id/scan` | Request vulnerability scan |
| GET | `/api/images/:id/scans` | Retrieve scan results |
| POST | `/api/images/:id/approve` | Approve image |
| POST | `/api/images/:id/reject` | Reject image |

Image approval endpoints will be restricted to authorised users or trusted automated processes.

---

# 16. Infrastructure Automation

## 16.1 Ansible

Ansible will automate infrastructure installation and configuration.

Responsibilities include:

1. Preparing the Ubuntu environment.
2. Installing k3s.
3. Configuring Kubernetes networking.
4. Installing Helm.
5. Deploying step-ca.
6. Deploying cert-manager.
7. Deploying Keycloak.
8. Deploying PostgreSQL.
9. Deploying Docker Distribution.
10. Configuring registry TLS and authentication.
11. Deploying Kyverno.
12. Applying security policies.
13. Deploying Launchpad components.
14. Installing monitoring services.

## 16.2 Configuration Management

Configuration will be stored in version-controlled files.

Sensitive values will be managed separately.

Ansible Vault will be used for bootstrap secrets.

## 16.3 Environment Configuration

The project will initially support a local development environment.

A separate staging configuration may be introduced later.

## 16.4 Idempotency

Ansible playbooks should be idempotent.

Repeated execution should not unnecessarily recreate infrastructure or modify correctly configured resources.

---

# 17. Development Environment

## 17.1 Host Environment

The development environment will consist of:

- Windows host.
- Ubuntu WSL2 distribution.
- VS Code with WSL integration.
- Docker tooling.
- k3s.
- Ansible.
- Helm.
- kubectl.

## 17.2 Filesystem

Project files will be stored within the WSL Linux filesystem.

For example:

`/home/localuser/dev/launchpad`

This avoids unnecessary filesystem performance and permission complications associated with Windows-mounted directories.

## 17.3 Resource Allocation

Suggested initial resource allocation:

| Resource | Starting allocation |
|---|---|
| WSL memory | 12 GB |
| WSL processors | 4 |
| WSL swap | 4 GB |
| Available disk space | 50–80 GB |

These are planning estimates.

Actual requirements will depend on the number of running services and the host machine's available resources.

## 17.4 Local Networking

The platform will use internal DNS names.

Examples include:

- `launchpad.internal`
- `auth.launchpad.internal`
- `registry.launchpad.internal`

These are proposed development hostnames, not registered public domains.

DNS resolution and routing must be configured so that browsers, developer tooling and Kubernetes workloads can reach the relevant endpoints.

## 17.5 Certificate Trust

The step-ca root certificate will be installed into the relevant trust stores.

These include:

- Ubuntu WSL.
- Windows, where required for browser access.
- Kubernetes container runtimes.
- Relevant application containers.

Trust distribution will be automated where practical.

---

# 18. Monitoring and Observability

## 18.1 Metrics

Prometheus will collect operational metrics.

Potential metrics include:

- Deployment counts.
- Deployment failures.
- Application health.
- CPU utilisation.
- Memory utilisation.
- Registry storage usage.
- Controller reconciliation failures.

## 18.2 Dashboards

Grafana will provide operational dashboards.

Dashboards may include:

- Platform overview.
- Application deployment status.
- Kubernetes resource utilisation.
- Registry storage usage.
- Security policy violations.

## 18.3 Logging

Loki will provide centralised log aggregation.

Launchpad will expose relevant application logs through its interface.

Access to logs will be restricted according to team permissions.

## 18.4 Audit Logging

Audit events will include:

- Authentication-related events.
- Application creation.
- Deployment changes.
- Application deletion.
- Permission changes.
- Image approval.
- Image rejection.
- Security policy violations.

Sensitive information must not be included in logs.

---

# 19. Testing Strategy

## 19.1 Unit Testing

Unit tests will cover:

- Business logic.
- Role validation.
- Team permissions.
- Deployment configuration validation.
- Image approval decisions.
- Resource configuration generation.

## 19.2 Integration Testing

Integration tests will cover:

- NestJS and PostgreSQL.
- NestJS and Keycloak.
- NestJS and Kubernetes.
- Deployment controller reconciliation.
- cert-manager and step-ca.
- Kubernetes and Docker Distribution.
- Kyverno policy enforcement.

## 19.3 End-to-End Testing

A complete end-to-end scenario will include:

1. User authentication.
2. Image publication.
3. Application registration.
4. Deployment request.
5. Kubernetes resource creation.
6. Certificate issuance.
7. Application availability.
8. Deployment status reporting.
9. Application deletion.

## 19.4 Security Testing

Security tests will include:

- Unauthenticated requests.
- Cross-team access attempts.
- Invalid tokens.
- Expired tokens.
- Unauthorised registry access.
- Deployment of public registry images.
- Privileged container requests.
- Invalid image signatures.
- Unapproved image deployment.
- Attempts to bypass admission policies.
- Secret exposure checks.

---

# 20. Development Roadmap

Development will be divided into fourteen phases.

| Phase | Focus | Deliverable |
|---|---|---|
| 1 | Development Environment | WSL configuration and Ansible setup |
| 2 | Kubernetes | Single-node k3s cluster |
| 3 | PKI | step-ca and cert-manager |
| 4 | Identity | Keycloak and PostgreSQL |
| 5 | Container Registry | Docker Distribution with TLS and authentication |
| 6 | Application Foundation | React, NestJS and PostgreSQL |
| 7 | Authentication | Keycloak integration |
| 8 | Deployment Controller | Kubernetes CRD and reconciliation |
| 9 | Application Deployment | End-to-end deployment through Launchpad |
| 10 | Admission Security | Kyverno registry restrictions |
| 11 | Vulnerability Scanning | Trivy integration |
| 12 | Image Approval | Automated approval workflow |
| 13 | Image Signing | Cosign and Kyverno signature verification |
| 14 | Observability | Monitoring, logging and operational improvements |

## 20.1 MVP Boundary

The MVP will be complete after Phase 10.

At that point, Launchpad should provide:

- Authentication.
- Authorisation.
- Private container registry.
- HTTPS.
- Application deployment.
- Dedicated deployment controller.
- Approved registry enforcement.

The complete software supply chain security workflow will be implemented in subsequent phases.

---

# 21. MVP Success Criteria

The MVP will be considered complete when:

- [ ] k3s runs successfully inside WSL.
- [ ] Infrastructure can be provisioned using Ansible.
- [ ] Keycloak is deployed.
- [ ] Users can authenticate through OIDC.
- [ ] Platform roles are enforced.
- [ ] step-ca issues certificates.
- [ ] cert-manager renews certificates.
- [ ] Launchpad is accessible over HTTPS.
- [ ] Docker Distribution is deployed.
- [ ] Registry authentication is enforced.
- [ ] Registry communications use HTTPS.
- [ ] Developers can publish container images.
- [ ] Kubernetes can retrieve images from the private registry.
- [ ] Developers can register applications.
- [ ] NestJS creates application custom resources.
- [ ] The deployment controller reconciles applications.
- [ ] Kubernetes deploys the requested applications.
- [ ] Applications receive HTTPS endpoints.
- [ ] Developers can view deployment status.
- [ ] Developers can delete authorised applications.
- [ ] Kyverno rejects images from unauthorised registries.
- [ ] Users cannot manage another team's applications.
- [ ] Critical workflows are covered by automated tests.

---

# 22. Advanced Security Success Criteria

The advanced security implementation will be considered complete when:

- [ ] Trivy scans container images.
- [ ] Vulnerability policies are enforced.
- [ ] Scan results are recorded.
- [ ] Images are automatically approved or rejected.
- [ ] Approved images are signed using Cosign.
- [ ] Signing credentials are restricted.
- [ ] Kyverno verifies image signatures.
- [ ] Deployments use immutable image digests.
- [ ] Unsigned images are rejected.
- [ ] Unapproved images are rejected.
- [ ] Approval decisions are auditable.
- [ ] Image security information is available through Launchpad.

---

# 23. Future Enhancements

Potential enhancements include:

### GitOps

Introduce Argo CD for declarative deployment management.

### CI/CD

Integrate GitHub Actions for automated builds, scanning, signing and deployment.

### Self-Service Infrastructure

Allow developers to provision:

- PostgreSQL databases.
- Redis instances.
- Message queues.
- Object storage.

### Advanced Registry Security

Introduce:

- Keycloak-backed registry authorisation.
- Repository-level permissions.
- Image retention policies.
- Automated garbage collection.
- Image promotion between environments.

### Advanced Software Supply Chain Security

Introduce:

- SBOM generation.
- Build provenance attestations.
- Automated rescanning.
- Approval revocation.
- Security policy exceptions.

### Advanced Kubernetes Security

Introduce:

- Mutual TLS.
- Workload identity.
- Additional admission policies.
- More granular Kubernetes RBAC.
- Network segmentation.

### Improved Helm download verification

- Introduce GPG verification for Helm installs

---

# 24. Project Success Definition

Launchpad will be considered successful when it demonstrates a complete, secure application deployment lifecycle.

A developer should be able to:

1. Authenticate through Keycloak.
2. Publish a container image to the private registry.
3. Submit the image for security validation.
4. Receive an automated approval decision.
5. Deploy the approved image through Launchpad.
6. Have the deployment reconciled by a dedicated Kubernetes controller.
7. Have Kubernetes enforce the required security policies.
8. Access the application over HTTPS.
9. Monitor the application's status.
10. Update or delete the application through the platform.

The platform should demonstrate that infrastructure complexity can be abstracted without removing security controls.

---

# 25. Final Architectural Summary

The approved architecture consists of the following components.

| Area | Component | Responsibility |
|---|---|---|
| User Interface | React | Developer interaction |
| Application API | NestJS | Business logic and authorisation |
| Database | PostgreSQL | Application metadata |
| Identity | Keycloak | Authentication |
| Kubernetes Controller | Go | Application reconciliation |
| Orchestration | k3s | Workload management |
| Certificate Authority | step-ca | Certificate issuance |
| Certificate Automation | cert-manager | Certificate lifecycle |
| Ingress | Traefik | HTTPS routing |
| Registry | Docker Distribution | Image storage |
| Vulnerability Scanning | Trivy | Image security analysis |
| Image Approval | NestJS | Approval coordination |
| Image Signing | Cosign | Cryptographic signing |
| Admission Control | Kyverno | Deployment policy enforcement |
| Infrastructure Automation | Ansible | Environment provisioning |
| Monitoring | Prometheus | Metrics |
| Dashboards | Grafana | Visualisation |
| Logging | Loki | Log aggregation |

All components will operate within a single-machine WSL-based development environment.

The platform will be developed incrementally, with the MVP establishing secure application deployment and subsequent phases introducing more advanced software supply chain security.

---

# 26. Final Project Statement

**Launchpad is a self-hosted, security-focused Internal Developer Platform that enables developers to deploy and manage containerised applications on Kubernetes through a centralised web interface.**

The platform combines:

- Full-stack application development.
- Kubernetes-native controller development.
- Centralised identity and access management.
- Private public key infrastructure.
- Automated infrastructure provisioning.
- Private container image storage.
- Software supply chain security.
- Policy-based deployment enforcement.

Its architecture is intentionally designed to provide practical experience with technologies and engineering patterns used in modern platform engineering and DevSecOps environments.

The project prioritises security, automation, modularity and reproducibility while remaining achievable within a single-machine development environment.

**The final objective is to build a functioning developer platform that demonstrates the complete journey from authenticated user interaction to secure, policy-controlled application deployment.**