# CIS Kubernetes Benchmark - Quick Checklist

## Control Plane
- [ ] API server --anonymous-auth=false
- [ ] API server --authorization-mode includes RBAC
- [ ] etcd encryption at rest enabled
- [ ] Audit logging enabled

## Worker Nodes
- [ ] kubelet --anonymous-auth=false
- [ ] kubelet --authorization-mode=Webhook
- [ ] Protect kubelet config files (permissions)

## Policies
- [ ] NetworkPolicies applied (default deny)
- [ ] Pod Security Standards enforced on namespaces
- [ ] No privileged containers allowed
- [ ] Resource requests/limits set on all pods
- [ ] Images from trusted registries only

## Runtime
- [ ] Falco or equivalent runtime detection running
- [ ] Regular vulnerability scanning of images
- [ ] Secrets not stored in plain ConfigMaps
