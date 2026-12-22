# Image Security Pipeline

A student project demonstrating a secure CI/CD pipeline for container images using GitHub Actions, Trivy, Cosign, SBOM, and Microsoft Azure.

## Project Overview

The goal of this project is to improve container image security throughout the CI/CD process.

The pipeline automatically builds a Docker image, scans it for critical vulnerabilities, pushes it to Azure Container Registry (ACR), generates a Software Bill of Materials (SBOM), and signs both the image and the SBOM using Cosign.

The planned final stage uses Kyverno in Azure Kubernetes Service (AKS) to enforce image signature verification before deployment.

## Technologies Used

- **GitHub Actions** – CI/CD automation
- **Docker** – Container image creation
- **Trivy** – Vulnerability scanning and SBOM generation
- **Cosign** – Container image and SBOM signing
- **Azure Container Registry (ACR)** – Container image storage
- **Azure Kubernetes Service (AKS)** – Planned Kubernetes environment
- **Kyverno** – Planned admission policies for image verification

## Pipeline Workflow

1. Checkout the GitHub repository.
2. Authenticate with Microsoft Azure using OpenID Connect (OIDC).
3. Log in to Azure Container Registry.
4. Build the Docker image.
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
