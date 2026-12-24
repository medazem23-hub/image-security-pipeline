# Image Security Pipeline – Dokumentationsbilder

Diese Auswahl enthält zentrale Screenshots für die Projektdokumentation. Die Bilder sind nach dem inhaltlichen Ablauf benannt.

## Empfohlene Verwendung

| Datei | Inhalt |
|---|---|
| `01-github-repository.webp` | GitHub-Repository als Projektübersicht |
| `02-workflow-job-and-permissions.webp` | GitHub-Actions-Job, Berechtigungen und Umgebungsvariablen |
| `03-workflow-azure-login-and-build.webp` | Azure-Anmeldung und Docker-Build im Workflow |
| `04-trivy-scan-configuration.webp` | Trivy-Konfiguration für den Image-Scan |
| `05-github-actions-job-steps.webp` | Pipeline-Schritte in GitHub Actions |
| `06-successful-workflow-run.webp` | Erfolgreicher Workflow-Lauf |
| `07-azure-cli-installation-check.png` | Azure-CLI-Version auf dem lokalen Rechner |
| `08-sbom-generation.png` | Erstellung der SBOM mit Trivy |
| `09-cosign-sbom-signing.png` | Signierung der SBOM mit Cosign |
| `10-cosign-sbom-verification.png` | Verifizierung der SBOM-Signatur |
| `11-cosign-image-signing.png` | Signierung des Docker-Images mit Cosign |
| `12-cosign-image-verification.png` | Erfolgreiche Verifizierung der Docker-Image-Signatur |
## Architekturübersicht

Die Architekturübersicht zeigt den vollständigen Ablauf der Image Security Pipeline – von GitHub Actions über Azure Container Registry bis zur lokalen Kubernetes-Umgebung mit Kyverno.

### Architekturdiagramm

![Image Security Pipeline Architecture](architecture-overview.png)

### Quelldateien

- `architecture-overview.png` – Architekturdiagramm als Bild
- `Image-Security-Pipeline.drawio` – Bearbeitbare draw.io-Quelldatei

### Implementierte Sicherheitskontrollen

- Trivy Vulnerability Scanning
- SBOM Generation
- Cosign Image and SBOM Signing
- Azure Container Registry
- Kyverno Admission Control
- Blockierung unsignierter Images
- Blockierung von `latest`-Tags und fremden Registries
