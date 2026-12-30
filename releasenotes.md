# DockerKubernetes

## Release Notes

**Date** - **30 December 2026**

- Synced `README.md` repository structure with actual files (`Docker-project/nginx-redis-docker-compose.yaml` and `docs/DockerKubernetes-commands.txt`).
- Removed references to missing command files (`docker-and-compose-commands.md` and `kubernetes-commands.txt`).
- Added production Docker & Kubernetes labs: multi-stage `Dockerfile` (`Docker-project/multi-stage-dockerfile/Dockerfile`), `deployment-probes-limits.yaml` (probes, requests/limits, RollingUpdate), `hpa.yaml` (`autoscaling/v2`), `network-policy.yaml`, and `ingress.yaml`.
- Resolved Hadolint `DL3066` (numeric UID/GID `10001:10001`) and `DL3025` (JSON exec notation for `HEALTHCHECK CMD`) to pass `Code Lint` checks.

---
**Date** - **23 December 2026**

- Initialized repository with standardized template files and documentation.
- Configured standard branches (`master`, `release`) and automated GitHub Pages deployment.
- Pre-configured centralized, reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.

---
For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
