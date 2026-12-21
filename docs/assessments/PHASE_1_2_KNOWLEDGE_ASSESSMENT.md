# Launchpad: Phase 1 and Phase 2 Knowledge Assessment

## Development Environment, Ansible, Kubernetes and Persistent Storage

**Project:** Launchpad  
**Assessment:** Phases 1 and 2  
**Status:** Completed  
**Format:** Theory, practical troubleshooting and scenario-based questions

---

# 1. Assessment Overview

This assessment evaluates understanding of the technologies introduced during the first two phases of Launchpad.

## Phase 1: Development Environment

Topics covered:

- WSL1 and WSL2
- Linux service management
- Linux permissions
- Environment variables
- Ansible inventory
- Idempotency
- Privilege escalation
- Ansible execution results

## Phase 2: Kubernetes Infrastructure

Topics covered:

- k3s
- Container runtimes
- Kubernetes resources
- Kubernetes networking
- Kubeconfig security
- PersistentVolumes
- PersistentVolumeClaims
- StorageClasses
- Kubernetes troubleshooting

## Additional Practical Assessment

A persistent storage exercise was completed to reinforce understanding of Kubernetes storage lifecycles.

This included:

- Creating a PersistentVolumeClaim.
- Dynamically provisioning a PersistentVolume.
- Mounting storage into a Pod.
- Writing persistent data.
- Deleting and recreating a Pod.
- Verifying data persistence.
- Investigating reclaim policies.

---

# 2. Questions

## Section A: WSL and Development Environment

### Question 1: WSL Architecture

What is the difference between WSL1 and WSL2?

Why is WSL2 more suitable for running k3s?

### Question 2: systemd

What is systemd responsible for?

Why does k3s benefit from systemd?

What command would you use to check whether the k3s service is running?

### Question 3: Linux Permissions

Consider the following file:

```text
-rw-r--r-- 1 root root 1024 Dec 20 12:00 config.yaml
```

The current Linux user is `localuser`.

1. Can `localuser` read the file?
2. Can `localuser` modify the file?
3. What command would make `localuser` the owner?

### Question 4: Environment Variables

What is the purpose of the `PATH` environment variable?

Why might an application be installed successfully but its executable remain unavailable from the terminal?

---

## Section B: Ansible

### Question 5: Ansible Inventory

Consider the following inventory:

```ini
[local]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3
```

Explain:

1. `[local]`
2. `localhost`
3. `ansible_connection=local`
4. `ansible_python_interpreter=/usr/bin/python3`

### Question 6: Idempotency

What does idempotency mean in infrastructure automation?

Why is idempotency important?

If the same playbook is executed twice, should the second execution always report `changed=0`?

### Question 7: Privilege Escalation

Consider:

```yaml
- name: Configure Launchpad development environment
  hosts: local
  become: true
```

1. What does `become: true` do?
2. Why do some tasks require elevated privileges?
3. Would you normally use `become: true` when creating files in your own home directory?

### Question 8: Ansible Execution Results

Ansible reports:

```text
ok=8 changed=2 unreachable=0 failed=0
```

Explain each value.

Does `changed=2` necessarily indicate a problem?

---

## Section C: Kubernetes

### Question 9: k3s

What is k3s?

How does it differ from a conventional Kubernetes distribution?

Why is it suitable for Launchpad?

### Question 10: Container Runtimes

1. What container runtime does k3s use by default?
2. What does a container runtime do?
3. Why can Kubernetes run containers without Docker Engine?

### Question 11: Kubernetes Objects

Consider:

```bash
kubectl create deployment nginx \
    --image=nginx:stable \
    --namespace=launchpad-test
```

Explain the relationship between:

- Deployment
- ReplicaSet
- Pod
- Container

Which component maintains the desired number of Pod replicas?

### Question 12: Kubernetes Networking

Consider:

```bash
kubectl port-forward deployment/nginx 8080:80 -n launchpad-test
```

1. What does this command do?
2. Why can NGINX be accessed through `localhost:8080`?
3. Does this permanently expose NGINX outside Kubernetes?

### Question 13: Kubernetes Configuration and Permissions

Consider:

```text
Unable to read /etc/rancher/k3s/k3s.yaml
permission denied
```

1. What information does a kubeconfig contain?
2. Why is the original file protected?
3. Why were permissions set to `0600`?
4. What does the `KUBECONFIG` environment variable do?

### Question 14: Kubernetes Persistent Storage

Explain the difference between:

- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)
- StorageClass

Why is persistent storage important for PostgreSQL and Docker Distribution?

### Question 15: ImagePullBackOff

Consider:

```text
NAMESPACE        NAME                     READY   STATUS
launchpad-test   nginx-7d8f9b6c5-abcde   0/1     ImagePullBackOff
```

1. What does `ImagePullBackOff` mean?
2. What commands would you use to investigate?
3. Identify at least two possible causes.

---

## Section D: Persistent Storage Knowledge Check

### Question 16: PVC Binding

Why might a PVC remain in the `Pending` state until a Pod is created?

### Question 17: PVC Protection

What happens if a PVC is deleted while a Pod is still using it?

Will Kubernetes immediately delete the underlying storage?

### Question 18: Volume Expansion

Suppose a PVC requests:

```yaml
storage: 1Gi
```

You change the request to:

```yaml
storage: 5Gi
```

Will Kubernetes automatically increase the volume size?

What determines whether expansion is supported?

### Question 19: Multi-Node Storage

Why might the `local-path` StorageClass be unsuitable for a production Kubernetes cluster containing multiple nodes?

### Question 20: PostgreSQL Persistence

PostgreSQL stores database files at:

```text
/var/lib/postgresql/data
```

How would you configure Kubernetes to ensure these files survive container replacement?

---

## Section E: Persistent Storage Lifecycle

Assume the following resources exist:

- PostgreSQL Pod
- PVC named `postgres-data`
- Dynamically provisioned PV
- `local-path` StorageClass
- Reclaim policy: `Delete`

### Question 21: Pod Deletion

You execute:

```bash
kubectl delete pod postgres
```

What happens to:

1. The Pod?
2. The PVC?
3. The PV?
4. The database files?

### Question 22: Pod Recreation

You recreate the PostgreSQL Pod using the same PVC.

Should PostgreSQL be able to access its previous data?

Explain why.

### Question 23: PVC Deletion

You delete the PostgreSQL Pod and then execute:

```bash
kubectl delete pvc postgres-data
```

What happens to:

1. The PVC?
2. The PV?
3. The underlying database files?

How would the result differ if the PV used the `Retain` reclaim policy?

---

# 3. Model Answers

## Question 1: WSL Architecture

WSL1 uses a compatibility layer that translates Linux system calls into operations supported by Windows.

WSL2 runs a real Linux kernel inside a lightweight virtual machine.

WSL2 is more suitable for Kubernetes because it provides Linux kernel functionality required for:

- Namespaces
- Control groups
- Container networking
- Filesystem isolation

## Question 2: systemd

systemd is a Linux system and service manager.

It manages service startup, shutdown, dependencies and logging.

k3s benefits from systemd because it can be managed as a system service.

Useful commands:

```bash
systemctl status k3s
sudo systemctl restart k3s
sudo systemctl enable k3s
journalctl -u k3s
```

systemd manages the k3s service.

k3s manages the Kubernetes cluster.

## Question 3: Linux Permissions

Given:

```text
-rw-r--r-- 1 root root config.yaml
```

The owner has read/write permissions.

The group and other users have read permissions.

Therefore, assuming no additional ACL restrictions:

- `localuser` can read the file.
- `localuser` cannot modify the file.

Change ownership using:

```bash
sudo chown localuser:localuser config.yaml
```

Alternatively:

```bash
sudo chown "$(whoami):$(id -gn)" config.yaml
```

## Question 4: PATH

`PATH` contains directories searched by the shell when resolving executable commands.

Example:

```bash
echo "$PATH"
```

An application may be installed but unavailable because:

- Its executable directory is absent from PATH.
- The executable was not created.
- The executable is not accessible or executable.
- The shell has not loaded updated configuration.

In Launchpad's case, pipx initially exposed `ansible-community` but not the `ansible` executable.

Installing `ansible-core` resolved the issue.

## Question 5: Ansible Inventory

`[local]` defines an inventory group.

`localhost` identifies the local machine.

`ansible_connection=local` instructs Ansible to execute tasks locally rather than using SSH.

`ansible_python_interpreter=/usr/bin/python3` specifies the Python interpreter used for Python-based Ansible modules.

## Question 6: Idempotency

Idempotency means repeatedly applying an operation produces the same intended final state.

For example:

```yaml
- name: Install Git
  ansible.builtin.apt:
    name: git
    state: present
```

Repeated execution does not reinstall Git unnecessarily.

However, `changed=0` is not guaranteed.

External modifications may require Ansible to restore the desired state.

Some poorly designed tasks may also report changes on every execution.

## Question 7: Privilege Escalation

`become: true` enables privilege escalation.

The default method on typical Linux systems is `sudo`.

It is needed for operations such as:

- Installing system packages.
- Modifying protected configuration.
- Managing system services.

It is generally unnecessary when creating files owned by the current user.

Unnecessary privilege escalation can create root-owned files and cause permission problems.

## Question 8: Ansible Results

Given:

```text
ok=8 changed=2 unreachable=0 failed=0
```

- `ok=8`: Eight successful task results.
- `changed=2`: Two successful tasks reported modifications.
- `unreachable=0`: No managed hosts were unreachable.
- `failed=0`: No task failures.

The changed count is included within the successful task count.

Changes are not necessarily errors.

## Question 9: k3s

k3s is a lightweight, fully functional Kubernetes distribution.

It simplifies Kubernetes installation and bundles several components.

These commonly include:

- containerd
- Flannel
- CoreDNS
- Traefik
- Local Path Provisioner
- Metrics Server

It is appropriate for Launchpad because the project runs on a single WSL machine with limited resources.

## Question 10: Container Runtimes

k3s uses containerd by default.

A container runtime manages operations such as:

- Pulling images.
- Creating containers.
- Starting containers.
- Stopping containers.
- Managing container execution.

Kubernetes communicates with containerd through the Container Runtime Interface (CRI).

Docker Engine is not required because Kubernetes can use containerd directly.

## Question 11: Kubernetes Objects

The relationship is:

Deployment → ReplicaSet → Pod → Container

A Deployment manages application rollout and desired state.

A ReplicaSet maintains the desired number of matching Pods.

A Pod contains one or more containers sharing networking and storage resources.

A container runs an application process using a container image.

A Deployment may manage multiple ReplicaSets during rolling updates.

These ReplicaSets represent different revisions of the same workload.

## Question 12: Port Forwarding

The command:

```bash
kubectl port-forward deployment/nginx 8080:80 -n launchpad-test
```

Forwards traffic from local port 8080 to port 80 of a selected Pod belonging to the Deployment.

The connection is established through Kubernetes API mechanisms.

By default, the forwarding process binds to localhost.

It remains active only while the port-forward process and connection remain active.

It does not create a permanent Ingress or Service endpoint.

## Question 13: Kubeconfig

A kubeconfig contains:

- Cluster API endpoints.
- Certificate authority information.
- Authentication credentials.
- Users.
- Contexts.

The k3s administrative kubeconfig is protected because it provides privileged cluster access.

Permissions:

```bash
chmod 600 ~/.kube/config
```

Allow the file owner to read and write the file.

The `KUBECONFIG` environment variable identifies the configuration file or files used by Kubernetes client tools.

Example:

```bash
export KUBECONFIG="$HOME/.kube/config"
```

## Question 14: Persistent Storage

A PersistentVolume represents storage available to the Kubernetes cluster.

A PersistentVolumeClaim requests storage with specified characteristics.

A StorageClass defines how storage is provisioned.

Examples include:

- Local filesystem storage.
- Network-attached storage.
- Cloud block storage.

Persistent storage allows data to survive Pod and container replacement.

This is important for PostgreSQL database files and Docker Distribution image storage.

## Question 15: ImagePullBackOff

`ImagePullBackOff` indicates Kubernetes has failed to retrieve a container image and is delaying subsequent retry attempts.

Investigate using:

```bash
kubectl describe pod <POD_NAME> -n launchpad-test
```

```bash
kubectl get events -n launchpad-test
```

```bash
kubectl describe deployment nginx -n launchpad-test
```

Possible causes include:

- Incorrect image name.
- Missing image tag.
- Registry authentication failure.
- Registry network failure.
- DNS resolution failure.
- TLS certificate trust failure.
- Registry rate limiting.

## Question 16: PVC Binding

A PVC may remain Pending because its StorageClass uses:

```yaml
volumeBindingMode: WaitForFirstConsumer
```

This delays provisioning or binding until a Pod using the PVC is scheduled.

The alternative is:

```yaml
volumeBindingMode: Immediate
```

A PVC does not inherently require a Pod before it can become bound.

## Question 17: PVC Protection

If a PVC is deleted while a Pod is using it, Kubernetes normally accepts the deletion request but delays completing deletion.

The PVC may remain in `Terminating`.

The `kubernetes.io/pvc-protection` finalizer prevents deletion while the claim is in use.

Once the Pod releases the PVC, deletion can proceed.

The underlying storage lifecycle depends on the PV reclaim policy.

## Question 18: Volume Expansion

Increasing a PVC's requested size requires submitting the updated configuration.

For example:

```bash
kubectl apply -f pvc.yaml
```

Expansion requires support from:

- The StorageClass configuration.
- The storage provisioner.
- The underlying storage system.
- The filesystem or volume type.

A StorageClass may specify:

```yaml
allowVolumeExpansion: true
```

However, this setting alone does not guarantee that the provisioner supports expansion.

PVC shrinking is generally unsupported.

## Question 19: Multi-Node Storage

Local-path storage is associated with the filesystem of a particular Kubernetes node.

If a Pod is rescheduled to another node, the replacement Pod may not be able to access the original data.

For production multi-node clusters, alternatives include:

- Network-attached storage.
- Distributed storage such as Longhorn or Ceph.
- Cloud block storage.

Each alternative has its own availability and attachment constraints.

## Question 20: PostgreSQL Persistence

Create a PVC and mount it at PostgreSQL's configured data directory.

Example:

```yaml
volumeMounts:
  - name: postgres-data
    mountPath: /var/lib/postgresql/data

volumes:
  - name: postgres-data
    persistentVolumeClaim:
      claimName: postgres-pvc
```

The PVC must exist in the same namespace as the Pod.

PostgreSQL must be configured to write its database files to the mounted location.

For managed deployments, a StatefulSet or PostgreSQL operator is generally preferable to an unmanaged Pod.

## Question 21: Pod Deletion

Deleting the PostgreSQL Pod:

- Deletes the Pod.
- Leaves the PVC intact.
- Leaves the PV intact.
- Preserves the database files.

The persistent storage lifecycle is independent of the Pod lifecycle.

## Question 22: Pod Recreation

The replacement PostgreSQL Pod can access its previous data when it mounts the same PVC.

This assumes:

- The PV remains available.
- The volume can be mounted.
- Filesystem permissions are correct.
- PostgreSQL uses the correct data directory.

## Question 23: PVC Deletion

With:

```yaml
reclaimPolicy: Delete
```

Deleting the PVC normally results in:

1. PVC deletion.
2. PV release.
3. Storage provisioner cleanup.
4. PV deletion.
5. Deletion of the underlying storage data.

With:

```yaml
reclaimPolicy: Retain
```

The PV and underlying data are preserved.

The PV normally enters the `Released` state.

Manual intervention may be required before the storage can be reused.

---

# 4. Assessment Results

## Original Questions 1–15

| Question | Topic | Score |
|---|---|---|
| 1 | WSL architecture | 5/5 |
| 2 | systemd | 3.5/5 |
| 3 | Linux permissions | 3/5 |
| 4 | PATH | 5/5 |
| 5 | Ansible inventory | 4/5 |
| 6 | Idempotency | 5/5 |
| 7 | Privilege escalation | 5/5 |
| 8 | Ansible results | 4/5 |
| 9 | k3s | 5/5 |
| 10 | Container runtimes | 4/5 |
| 11 | Kubernetes objects | 4.5/5 |
| 12 | Port forwarding | 4/5 |
| 13 | Kubeconfig security | 5/5 |
| 14 | Persistent storage | 3/5 |
| 15 | ImagePullBackOff | 4.5/5 |
| **Total** | | **64.5/75 (86%)** |

## Persistent Storage Assessment

| Question | Topic | Score |
|---|---|---|
| 16 | PVC binding | 3/5 |
| 17 | PVC protection | 4/5 |
| 18 | Volume expansion | 4/5 |
| 19 | Multi-node storage | 2.5/5 |
| 20 | PostgreSQL persistence | 4/5 |
| **Total** | | **17.5/25 (70%)** |

## Storage Lifecycle Assessment

| Question | Topic | Score |
|---|---|---|
| 21 | Pod deletion | 5/5 |
| 22 | Pod recreation | 5/5 |
| 23 | PVC deletion | 0/5 |
| **Total** | | **10/15 (67%)** |

## Combined Results

| Assessment | Score |
|---|---|
| Phases 1–2 | 64.5/75 |
| Persistent storage | 17.5/25 |
| Storage lifecycle | 10/15 |
| **Overall** | **92/115 (80%)** |

---

# 5. Key Lessons

## Linux and WSL

- WSL2 uses a real Linux kernel.
- systemd manages Linux services.
- Linux permissions determine file access.
- PATH controls executable discovery.
- Administrative privileges should be used only when necessary.

## Ansible

- Inventories define managed hosts and groups.
- Inventory variables configure Ansible connections.
- Idempotency maintains a consistent desired state.
- `become` enables privilege escalation.
- Successful tasks can report changes without indicating errors.

## Kubernetes

- Deployments manage application rollout.
- ReplicaSets maintain Pod counts.
- Pods contain application containers.
- containerd executes containers.
- Port forwarding provides temporary access.
- kubeconfig contains sensitive cluster credentials.

## Persistent Storage

- PVs represent persistent storage.
- PVCs request persistent storage.
- StorageClasses define provisioning behaviour.
- Volume binding can be immediate or delayed.
- Pod deletion normally preserves PVC-backed data.
- PVC deletion can trigger permanent data deletion.
- Reclaim policies determine what happens to released storage.
- Local-path volumes are tied to individual nodes.

---

# 6. Recommended Revision Topics

Before or during Phase 3, revisit:

1. Kubernetes PersistentVolume reclaim policies.
2. PVC binding modes.
3. Local versus network-attached storage.
4. Kubernetes Service and Ingress networking.
5. Linux file ownership and permissions.
6. The relationship between systemd, containerd and Kubernetes.

These topics will become increasingly relevant when deploying stateful infrastructure components such as step-ca, Keycloak, PostgreSQL and Docker Distribution.

---

# 7. Assessment Conclusion

The Phase 1 and Phase 2 assessments demonstrate a good understanding of the infrastructure foundations used by Launchpad.

The strongest areas were:

- WSL architecture.
- Ansible automation.
- Kubernetes workload management.
- Container runtime fundamentals.
- Kubernetes troubleshooting.

The principal area requiring additional attention was Kubernetes persistent storage lifecycle management, particularly the distinction between Pod deletion and PVC deletion.

The overall assessment result was:

**92/115 (80%)**

The knowledge demonstrated is sufficient to proceed with Phase 3: Private Certificate Authority and Certificate Management.

Future assessments should revisit persistent storage concepts to reinforce long-term understanding.
