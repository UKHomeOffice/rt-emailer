---
applyTo: "kube/**"
---

# Kubernetes Deployment Instructions

- Preserve the `kd` template expressions (for example, `{{.IMAGE_VERSION}}` and `{{.KUBE_NAMESPACE}}`); they are rendered during deployment.
- Keep resource names, labels, selectors, configuration keys, and secret references consistent across the manifests and deployment scripts.
- Do not add credentials or secret values to manifests, scripts, or committed configuration. Reference secrets provided by the deployment environment.
- Keep deployment-script changes compatible with the existing `kube/bin/deploy.sh` flow and its dry-run before applying resources.
- Make security-sensitive workload settings explicit and consistent with existing manifests, including non-root execution and read-only mounts where used.
