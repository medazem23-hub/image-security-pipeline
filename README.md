# Image Security Pipeline

A student project demonstrating a secure CI/CD pipeline for container images using GitHub Actions, Trivy, Cosign, SBOM, Microsoft Azure Container Registry, Docker Desktop, kind, and Kyverno.

## Project Overview

The goal of this project is to improve container image security throughout the CI/CD process.

The pipeline automatically builds Docker images, scans them for vulnerabilities using Trivy, generates a Software Bill of Materials (SBOM), and signs both the container image and the SBOM using Cosign.

The signed container images and signatures are stored in Azure Container Registry (ACR).

For the Kubernetes deployment stage, a local Kubernetes cluster is operated using Docker Desktop and kind. Kyverno enforces admission policies to verify image signatures and restrict which images can be deployed.

## Architecture



## Technologies Used

- **GitHub Actions** – CI/CD automation
- **Docker** – Container image creation
- **Trivy** – Vulnerability scanning and SBOM generation
- **Cosign** – Container image and SBOM signing and verification
- **Azure Container Registry (ACR)** – Private container image storage
- **Docker Desktop** – Local container runtime
- **kind** – Local Kubernetes cluster
- **Kyverno** – Kubernetes admission control and security policies

## Pipeline Workflow

1. Checkout the GitHub repository.
2. Authenticate with Microsoft Azure using OpenID Connect (OIDC).
3. Log in to Azure Container Registry.
4. Build the Docker image.
5. Scan the image with Trivy.
6. Generate an SBOM in CycloneDX format.
7. Push the image to ACR.
8. Sign the container image and SBOM using Cosign.
9. Verify the image and SBOM signatures.

## Kubernetes Admission Control

The local Kubernetes environment uses Docker Desktop, kind, and Kyverno.

Three security policies have been implemented:

1. **Disallow latest tag** – Blocks container images using the `latest` tag.
2. **Allow own registry** – Allows only images from the project's Azure Container Registry.
3. **Verify image signature** – Requires a valid Cosign signature from the authorized GitHub Actions identity.

## Project Documentation

Screenshots and architecture documentation are available in the `image-security-pipeline-docs` directory.

The documentation includes:

- CI/CD pipeline execution
- Trivy vulnerability scanning
- SBOM generation and signing
- Cosign image signing and verification
- Kubernetes and Kyverno configuration
- Security policy test results
- Architecture overview

## Project Status

The CI/CD pipeline and Kubernetes admission control stage have been implemented and tested successfully.

The project demonstrates how container image vulnerabilities, image signatures, trusted registries, and Kubernetes admission policies can be combined to improve software supply chain security.

## Disclaimer

This repository is a university student project developed for educational purposes.

5. Scan the image with Trivy for critical vulnerabilities.
6. Push the image to ACR.
7. Sign the container image with Cosign.
8. Generate an SBOM in CycloneDX format.
9. Sign the SBOM with Cosign.
10. Verify the image and SBOM signatures.

## Current Implementation Status

- [x] GitHub Actions workflow
- [x] Azure authentication using OIDC
- [x] Azure Container Registry setup
- [x] Docker image build and push
- [x] Trivy vulnerability scanning
- [x] SBOM generation
- [x] SBOM signing and verification
- [x] Container image signing and verification
- [ ] AKS cluster deployment
- [ ] Kyverno installation and policy configuration
- [ ] Verification of signed images during Kubernetes deployment

## Repository Documentation

Screenshots documenting the implementation steps are available in the project documentation folder.

## Project Status

The CI/CD pipeline, vulnerability scanning, SBOM generation, and Cosign signing and verification have been implemented successfully. The Kubernetes admission control stage with AKS and Kyverno is the next implementation phase.

## Disclaimer

This repository is a university student project developed for educational purposes.
