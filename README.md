# ObjectLens Helm Chart

This repository contains the Helm chart for deploying ObjectLens, an object storage browser and catalog for S3-compatible storage systems.

The chart deploys:
- A FastAPI backend service that manages S3 connections and indexes metadata.
- A Nuxt-based frontend dashboard.
- Optional ingress and persistent storage configuration.

## Prerequisites

- Kubernetes 1.20+
- Helm 3.8.0+ (for OCI registry support)

## Quick Start

### Install from OCI Registry

The chart is published to GitHub Container Registry (GHCR) as an OCI package. You can install it directly:

```bash
helm upgrade --install objectlens oci://ghcr.io/kubehive-io/objectlens/helm-chart \
  --namespace objectlens \
  --create-namespace \
  --set secret.cephS3EndpointUrl="http://your-s3-endpoint" \
  --set secret.cephS3AccessKeyId="your-access-key" \
  --set secret.cephS3SecretAccessKey="your-secret-key"
```

### Install from Local Source

If you have cloned this repository locally, run the installation command from the repository root:

```bash
helm upgrade --install objectlens ./chart \
  --namespace objectlens \
  --create-namespace
```

## Configuration

You can customize your installation by overriding variables in a custom `values.yaml` file or passing parameters using `--set`.

### Key Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `backend.replicaCount` | Number of backend replicas | `1` |
| `backend.image.repository` | Backend container image | `ghcr.io/kubehive-io/objectlens/service` |
| `backend.env.databaseUrl` | SQLite database location inside the container | `sqlite:////data/objectlens.db` |
| `backend.persistence.type` | Storage type for database (`emptyDir` or `pvc`) | `emptyDir` |
| `backend.persistence.pvc.storageClass` | StorageClass name for database PVC | `""` |
| `frontend.replicaCount` | Number of frontend replicas | `1` |
| `frontend.image.repository` | Frontend container image | `ghcr.io/kubehive-io/objectlens/web-ui` |
| `ingress.enabled` | Whether to create an Ingress resource (cannot be used with Gateway API) | `false` |
| `ingress.hosts[0].host` | Ingress hostname | `objectlens.local` |
| `gateway.enabled` | Enable Gateway API HTTPRoute routing (recommended primary path) | `true` |
| `gateway.gatewayName` | Name of the Gateway to attach the HTTPRoute to | `objectlens-gateway` |
| `mcpServer.enabled` | Enable the Model Context Protocol (MCP) server | `false` |
| `mcpServer.service.port` | Port of the MCP server service | `8000` |
| `secret.create` | Generate S3 credentials secret automatically | `true` |
| `secret.cephS3EndpointUrl` | S3 endpoint URL | `https://rgw.example.internal` |
| `secret.cephS3AccessKeyId` | S3 access key ID | `replace-me` |
| `secret.cephS3SecretAccessKey` | S3 secret access key | `replace-me` |
| `networkPolicy.enabled` | Enable network isolation for backend and frontend pods | `false` |
| `networkPolicy.type` | Network policy type (`cilium` or `kubernetes`) | `cilium` |

For a complete list of settings, see [chart/values.yaml](./chart/values.yaml).

## Uninstallation

To uninstall and purge the deployment:

```bash
helm uninstall objectlens --namespace objectlens
```
