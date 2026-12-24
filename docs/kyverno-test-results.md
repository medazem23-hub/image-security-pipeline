
# Kyverno Security Policy Test Results

## Overview

Three Kyverno policies were implemented and tested in the local Kubernetes cluster running with Docker Desktop and kind.

## 1. Disallow Latest Tag

**Policy:** `disallow-latest-tag`

**Objective:** Prevent deployment of container images using the `latest` tag.

**Test:**
```powershell
kubectl run test-latest --image=nginx:latest
```

**Expected result:** Pod creation denied.

**Actual result:** Kyverno rejected the request.

## 2. Allow Own Registry

**Policy:** `allow-own-registry`

**Objective:** Only allow images from the project's Azure Container Registry.

**Test:** Attempted to deploy an image from Docker Hub.

**Expected result:** Pod creation denied.

**Actual result:** Kyverno rejected the foreign registry image.

## 3. Verify Image Signature

**Policy:** `verify-image-signature`

**Objective:** Require a valid Cosign signature from the authorized GitHub Actions identity.

### Positive Test – Signed Image

**Image:** Signed image from Azure Container Registry.

**Expected result:** Image admitted.

**Actual result:** Pod successfully started with status `1/1 Running`.

### Negative Test – Unsigned Image

**Image:** `student-security-app:unsigned-test`

**Expected result:** Image rejected.

**Actual result:** Kyverno denied the request.

Error message:
`no signatures found`

## Policy Status

All three Kyverno policies reported `READY = true`.

## Conclusion

The tests demonstrate that Kyverno enforces the configured container security policies:

- Images using the `latest` tag are blocked.
- Images from unauthorized registries are blocked.
- Unsigned images are rejected.
- The tested signed ACR image is admitted successfully.

The implementation demonstrates container image admission control using Cosign and Kyverno in a local Kubernetes environment.

## Test Evidence

### 1. Signed Image Accepted
The signed container image from Azure Container Registry was successfully admitted by Kyverno.

![Signed image accepted](../image-security-pipeline-docs/docs/screenshots/20-signed-image-accepted.png.png)

### 2. Unsigned Image Blocked
Kyverno successfully denied the unsigned image because no valid Cosign signature was found.

![Unsigned image blocked](../image-security-pipeline-docs/docs/screenshots/21-unsigned-image-blocked.png.png)

### 3. Kyverno Policies Ready
All three Kyverno policies were successfully registered and reported READY.

![Kyverno policies ready](../image-security-pipeline-docs/docs/screenshots/22-kyverno-all-policies-ready.png.png)
