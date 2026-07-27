# ObjectLens Helm Chart Developer & AI Guidelines

This document provides architecture, layout, standards, and workflow instructions for the **ObjectLens Helm Chart** repository. It serves as a unified context document for human developers and any AI code assistants (such as Gemini, Cursor, Claude, Windsurf, or Copilot) to maintain consistency and quality.

---

## Technical Stack

- **Packaging & Deployment**: Helm 3, Kubernetes 1.20+, OCI container registries.
- **CI/CD**: GitHub Actions (linting, OCI packaging, and publishing to GHCR).
- **Application Components**: 
  - FastAPI service backend (`ghcr.io/kubehive-io/objectlens/service`)
  - Nuxt-based dashboard frontend (`ghcr.io/kubehive-io/objectlens/web-ui`)
  - FastMCP-based Model Context Protocol server (`ghcr.io/kubehive-io/objectlens/mcp-server`)

---

## Development Standards & Persona

When proposing, drafting, or executing modifications in this repository, align with this role:

### Senior Cloud Native Platform & DevOps Engineer
- **Philosophy**: Dry, production-ready, security-first Kubernetes deployments.
- **Standards**: Zero hardcoded secrets, highly configurable CPU/memory limits, flexible volume mounts, clean label matching, and standard annotations. Emojis and conversational AI fluff are prohibited in any generated documentation, comments, or commit messages.

---

## Directory Map

- `/chart` - Core Helm chart directory.
  - `/chart/Chart.yaml` - Chart metadata (version, description, API version).
  - `/chart/values.yaml` - Default configuration and environment overrides.
  - `/chart/templates` - Kubernetes manifest templates.
    - `_helpers.tpl` - Standard reusable template helpers and label definitions.
    - `backend-deployment.yaml` - FastAPI service deployment.
    - `backend-service.yaml` - Service resource exposing the backend.
    - `backend-pvc.yaml` - Optional PersistentVolumeClaim for SQLite database storage.
    - `frontend-deployment.yaml` - Web UI dashboard deployment.
    - `frontend-service.yaml` - Service resource exposing the frontend.
    - `mcp-server-deployment.yaml` - Model Context Protocol server deployment.
    - `mcp-server-service.yaml` - Service resource exposing the MCP server.
    - `ingress.yaml` - Ingress rule routing traffic to exposed services (mutually exclusive with Gateway API).
    - `httproute.yaml` - Gateway API routing resource (recommended primary routing mechanism, mutually exclusive with Ingress).
    - `secret.yaml` - Configurable S3 credentials secret.
    - `networkpolicy-cilium.yaml` - Cilium-native endpoint security policies.
    - `networkpolicy-kubernetes.yaml` - Standard Kubernetes network policies.
- `/.github/workflows` - CI/CD pipeline definitions.
  - `release-chart.yml` - Validates, packages, and pushes OCI Helm packages to GHCR.

---

## Key Architecture Patterns

### 1. Multi-tier Service Layout
The chart splits ObjectLens into three logical tiers:
- **Backend**: Runs the API, writes to a local SQLite database file, and communicates with S3 storage.
- **Frontend**: Runs the client-facing UI and proxies API requests to the backend.
- **MCP Server**: FastMCP-based API bridging utility, running over SSE (Server-Sent Events) HTTP transport inside Kubernetes to expose toolsets to local/external AI agents.

### 2. S3 Credentials Management
Secrets should never be hardcoded. 
- If `secret.create` is `true`, a Kubernetes Secret containing S3 endpoint credentials is created dynamically from `secret.cephS3AccessKeyId` and `secret.cephS3SecretAccessKey`.
- If `secret.create` is `false`, users must supply an existing external secret name.

### 3. Database Persistence
The SQLite database stores metadata scans. 
- Setting `backend.persistence.type` to `pvc` provisions a PersistentVolumeClaim to ensure database files persist across pod restarts.
- Setting it to `emptyDir` uses ephemeral storage (best for stateless or ephemeral environments).

### 4. Routing Protocols (Ingress vs Gateway API)
Traffic can be routed using either standard Ingress or Kubernetes Gateway API (via `HTTPRoute` resources). 
- **Primary Method**: Gateway API is the recommended and default primary routing path (`gateway.enabled = true`, `ingress.enabled = false`).
- **Mutual Exclusivity**: You **must never** enable both routing mechanisms simultaneously. To prevent accidental double-routing configuration errors, both the Ingress and HTTPRoute templates include a fail-fast verification block:
  ```yaml
  {{- if and .Values.ingress.enabled .Values.gateway.enabled }}
  {{- fail "Both Ingress and Gateway API cannot be enabled simultaneously. Please enable only one." }}
  {{- end }}
  ```

### 5. Network Isolation Policies
Network policies restrict communication to minimal required vectors:
- **Frontend Pods**: Ingress is allowed on port `3000`. Egress is restricted to backend pods (port `8000`) and standard DNS resolution.
- **Backend Pods**: Ingress is allowed only from frontend and mcp-server pods (on port `8000`). Egress is allowed for DNS resolution and external S3 APIs (`world`).
- **MCP Server Pods**: Ingress is allowed on port `8000`. Egress is restricted to backend pods (port `8000`) and DNS resolution.

---

## Command Reference

Always run validation and template rendering checks before finalizing changes:

```bash
helm lint chart/                          # Check for syntax errors and standards issues
helm template objectlens ./chart          # Render templates locally to inspect YAML output
helm template objectlens ./chart -f my-vals.yaml # Render with custom overrides
```

---

## Guidelines for Making Changes

1. **Dry-Run Validation:** Always validate changes by running `helm template` and verifying the resulting YAML output against Kubernetes schema expectations.
2. **Synchronize Documentation:** If you add, modify, or deprecate a key in `chart/values.yaml`, you must immediately update the **Key Parameters** table in the main `README.md` to reflect the change.
3. **Labels and Selector Standards:** Ensure all new templates correctly include common labels generated by helper functions (`include "objectlens.labels" .`) to maintain service-selector consistency.
4. **No Fluff Comments:** Keep comments in templates or values direct and informative. Avoid obvious explanations.
