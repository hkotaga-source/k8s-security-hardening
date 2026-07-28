# Kubernetes Security Hardening

Practical security hardening manifests and policies for Kubernetes clusters.

## Contents

- **NetworkPolicies** – default deny + allow rules
- **Pod Security Standards** – restricted / baseline examples
- **Kyverno policies** – enforce best practices (no privileged, required labels, image registry)
- **Falco rules** – runtime detection examples
- **CIS-inspired checks** checklist

## Quick Apply

```bash
# Network policies
kubectl apply -f network-policies/

# Pod Security (namespace level)
kubectl apply -f pod-security/

# Kyverno (requires Kyverno installed)
kubectl apply -f kyverno/

# Falco custom rules (requires Falco)
kubectl apply -f falco/
```

## Recommended Order

1. Start with NetworkPolicies (default-deny)
2. Apply Pod Security Standards on namespaces
3. Install Kyverno and enforce policies
4. Deploy Falco for runtime threat detection

Created for SRE/DevOps portfolio – https://github.com/hkotaga-source
