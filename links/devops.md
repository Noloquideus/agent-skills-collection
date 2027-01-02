# DevOps and infrastructure

Deployment, local development and repeatable operations. Separate local, test and production environments; inspect manifests and credentials requirements before changing infrastructure.

## Containers and orchestration

| Name | URL | Use for |
| --- | --- | --- |
| Docker | https://docs.docker.com/ | Containers and local Compose stacks |
| Podman | https://podman.io/ | OCI container tooling |
| Kubernetes | https://kubernetes.io/docs/ | Container orchestration |
| kind | https://kind.sigs.k8s.io/ | Disposable local Kubernetes clusters |
| k3d | https://k3d.io/ | Lightweight local k3s clusters |
| Helm | https://helm.sh/ | Kubernetes package management |
| Kustomize | https://kustomize.io/ | Declarative manifest overlays |

## Cluster operations and delivery

| Name | URL | Use for |
| --- | --- | --- |
| K9s | https://github.com/derailed/k9s | Terminal cluster inspection |
| kubectl | https://kubernetes.io/docs/reference/kubectl/ | Official cluster CLI |
| Stern | https://github.com/stern/stern | Multi-pod log tailing |
| Argo CD | https://argo-cd.readthedocs.io/ | GitOps deployment |
| Flux | https://fluxcd.io/ | Kubernetes GitOps |
| GitHub Actions | https://docs.github.com/en/actions | Repository CI and release workflows |
| GitLab CI/CD | https://docs.gitlab.com/ci/ | Pipeline automation |

## Infrastructure and validation

| Name | URL | Use for |
| --- | --- | --- |
| OpenTofu | https://opentofu.org/ | Infrastructure as code |
| Ansible | https://docs.ansible.com/ | Repeatable configuration |
| Vault | https://developer.hashicorp.com/vault/docs | Secret management |
| External Secrets Operator | https://external-secrets.io/ | Sync approved secret stores into Kubernetes |
| kubeconform | https://github.com/yannh/kubeconform | Validate Kubernetes schemas |
| Hadolint | https://github.com/hadolint/hadolint | Dockerfile linting |
| Renovate | https://docs.renovatebot.com/ | Controlled dependency update PRs |
