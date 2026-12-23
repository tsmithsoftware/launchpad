# Launchpad | Phase 3 Learning Assessment

*Development tooling: Helm, Cosign and Smallstep CLI*

Scope: the installation and verification work completed so far. Initialising and deploying step-ca into k3s is a later Phase 3 milestone, not assessed here.

## How to use this assessment

Answer without consulting your playbooks first. Then verify your reasoning against your Ansible tasks, command output and the answer guide at the end. Write explanations in your own words, not just commands.

**Name:** __________________________   **Date:** ______________   **Score:** ______ / 30

## Part A | Explain the concepts (12 points)

### 1. Idempotency (2 pts)

What does idempotency mean in Ansible? Why should a second run of your Helm/Cosign/step installation tasks produce no installation changes?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 2. Task composition (2 pts)

Explain import_tasks versus include_tasks. Why is a block with rescue and always valid inside an imported task file?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 3. Download integrity (2 pts)

Distinguish a SHA-256 checksum, a cryptographic signature, and a verified signing identity. Which checks did you use for Helm, Cosign and Smallstep?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 4. Bootstrap trust (2 pts)

Explain how TUF root metadata, artifact.pub and trusted_root.json differ. Why must artifact.pub be obtained through an authenticated channel?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 5. Key-based versus keyless verification (2 pts)

Why did you use OpenSSL with artifact.pub to bootstrap Cosign, but Cosign verify-blob with certificate identity and issuer for Smallstep?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 6. Permissions and PATH (2 pts)

Explain mode 0644 versus 0755, why installation into /usr/local/bin usually requires become, and why /etc/environment need not be modified.

**Response:**

________________________________________________________________________________

________________________________________________________________________________

## Part B | Read and diagnose (10 points)

### 7. Version drift (2 pts)

An Ansible command uses creates: /usr/local/bin/helm. The desired Helm version changes, but the file exists. What happens and how would you fix it?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 8. Wrong bundle (2 pts)

The downloaded file is step_linux_0.31.1_amd64.tar.gz, but the bundle belongs to a .deb. Explain the failure and correct verification approach.

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 9. Unsafe execution (2 pts)

A task downloads Cosign with mode 0644, then immediately runs it to verify its own signature. Identify both problems and provide the correct order.

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 10. Archive path (2 pts)

The Smallstep tarball is verified, but copy cannot find /tmp/.../step. What inspection command and Ansible check would help?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

### 11. Failure handling (2 pts)

A tempfile task fails before setting a path. Why must cleanup in always guard access to temp_dir.path? What belongs in rescue?

**Response:**

________________________________________________________________________________

________________________________________________________________________________

## Part C | Practical checks (8 points)

### 12. Prove idempotency (2 pts)

Run your development playbook twice. Record the relevant skipped tasks and changed counts. Explain any changes unrelated to tool installation.

**Evidence / notes:**

________________________________________________________________________________

________________________________________________________________________________

### 13. Verify installed tools (2 pts)

Record command -v and version output for helm, cosign and step. Explain how version parsing handles extra metadata.

**Evidence / notes:**

________________________________________________________________________________

________________________________________________________________________________

### 14. Test verification failure safely (2 pts)

In a disposable copy of the task or a controlled test, substitute a mismatched Smallstep bundle or alter the downloaded archive. Predict the failing task and demonstrate that installation is blocked. Do not overwrite the working installation.

**Evidence / notes:**

________________________________________________________________________________

________________________________________________________________________________

### 15. Explain the dependency graph (2 pts)

Draw or describe the sequence Helm → Cosign → Smallstep CLI → future step-ca deployment. Which steps require Cosign, and which are Kubernetes workloads?

**Evidence / notes:**

________________________________________________________________________________

________________________________________________________________________________

## Self-assessment

| Competency | Confident / Developing / Review | Evidence or next action |
| --- | --- | --- |
| Ansible task control flow |  |  |
| Idempotency and version checks |  |  |
| Sigstore trust and signatures |  |  |
| Archive handling and permissions |  |  |
| Troubleshooting and verification |  |  |

## Scoring rubric

Each question is worth 2 points: 2 = accurate explanation with relevant mechanism or evidence; 1 = partially correct; 0 = incorrect or missing. Total 30. Suggested readiness: 25–30 strong; 19–24 revisit weak areas; 0–18 repeat practical exercises before CA deployment.

## Answer guide | Check after completing

1. Idempotent tasks converge on desired state; version checks skip downloads/install when already correct.

2. import_tasks is static, include_tasks dynamic. Imported task files may contain block/rescue/always; always handles cleanup for entered blocks.

3. Hash compares bytes with a reference; signature proves possession of signing key; identity policy establishes authorised signer. Helm SHA-256, Cosign artifact-key plus bundle, Smallstep identity-based bundle.

4. TUF root authenticates repository metadata; artifact.pub verifies Cosign artifact-key signatures; trusted_root.json contains Fulcio/Rekor and related trust material. An unauthenticated key can be substituted.

5. OpenSSL avoids executing an untrusted Cosign binary; after bootstrapping, Cosign verifies Smallstep bundle, GitHub Actions issuer and Smallstep workflow identity.

6. 0644 readable but not executable; 0755 executable. /usr/local/bin typically root-owned and already in PATH.

7. creates skips replacement even on version change. Use version comparison and copy of verified extracted binary.

8. Signature must match exact archive bytes. Download the .tar.gz.sigstore.json bundle and verify-blob with expected identity and OIDC issuer.

9. 0644 binary cannot execute, and self-verification alone is circular. Verify extracted signature with trusted artifact.pub using OpenSSL, then chmod, verify bundle, install.

10. tar -tzf lists paths; assert expected step_<version>/bin/step before extraction; copy from actual extracted path with remote_src: true.

11. A missing registered path can make cleanup fail; guard with is defined checks. rescue reports original failed task; always removes temp directory.

12. Second run should skip installation blocks; collect play recap and task results.

13. Use command -v, helm version --short, cosign version, step version; parse exact version reliably without assuming identical output formats.

14. Cosign verify-blob must return nonzero for tampered/mismatched data; installation should not proceed.

15. Helm is Kubernetes package manager; Cosign is verification tool; Smallstep CLI is client; step-ca is a future server deployed inside k3s.

## Reflection and next milestone

What did you initially misunderstand? Which task would you redesign now? What evidence would convince you the toolchain is reproducible on a fresh WSL installation?

Next milestone: design step-ca bootstrap, root/intermediate CA handling, provisioner configuration and Helm deployment into k3s. Keep these separate from this completed tooling assessment.
