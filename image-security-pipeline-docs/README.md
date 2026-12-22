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

## Hinweise

- Die Screenshots belegen den bisher implementierten Teil: GitHub Actions, Azure/ACR-Anbindung, Image-Build und Trivy-Scan sowie SBOM-/Cosign-Schritte, soweit diese im jeweiligen Workflow-Lauf sichtbar sind.
- Für den Bericht sollten zusätzlich gut lesbare Einzelbilder der Trivy-Ergebnisse (`0` gefundene Vulnerabilities), des ACR-Repositories mit dem Image-Tag `latest`, der SBOM-Erzeugung und der Cosign-Verifikation aufgenommen werden.
- Ein erfolgreicher Workflow-Lauf allein beweist noch nicht, dass Kyverno/AKS umgesetzt wurde. Dieser Teil ist separat zu dokumentieren, sobald er implementiert ist.
- Vor dem Einreichen prüfen, dass keine Secrets, Tokens oder persönlichen Zugangsdaten sichtbar sind.
