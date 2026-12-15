---
date: 2026-12-14
tags:
  - kubernetes
  - security
---

# Another day another CVE (Kubernetes edition)

In recent weeks we have encountered two CVEs related to Kubernetes [CVE-2026-126533](https://github.com/kubernetes/kubernetes/issues/144790) and an External Secrets Operator (ESO) related one [CVE-2026-130877](https://nvd.nist.gov/vuln/detail/cve-2026-130877). This post is about how we solved the latter of these related to ESO, since the solution was already swiftly provided for the first CVE see [here](https://access.redhat.com/security/cve/cve-2026-126533).

### Description of the ESO CVE-2026-130877

To my understanding the CVE allows for certain External Secret providers in a `ClusterSecretStore` or `SecretStore` resource can be used to trick the controller to send it's own service account token to a potential attackers endpoint, which can then be used for futher privilege escalation.

### Our solution

We have implemented what in essence is a `ValidatingAdmissionPolicy` limiting the providers allowed, but since we use Kyverno our implementation is slightly different from this.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: eso-allowed-providers
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: ["external-secrets.io"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["secretstores", "clustersecretstores"]
  validations:
    - expression: "has(object.spec.provider) && object.spec.provider.keys().all(k, k in ['aws'])"
      message: "SecretStore provider not in allowlist"

---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: eso-allowed-providers
spec:
  policyName: eso-allowed-providers
  validationActions: ["Deny"]
```

Since the AWS endpoint can only be overwritten in the controller, this should basically be enough.

If you where to use a provider with a configurable endpoint, I would advise to also do validation on the endpoint used in the spec if possible.

Lastly we also need to make sure we do not have any violation already present in our clusters.

### Our solution (part 2)

We later found out that we also needed to add a block for `ClusterGenerator` and `VaultDynnamicSecret` resources, so we also added this

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: deny-vaultdynamicsecret-vap
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["generators.external-secrets.io"]
        apiVersions: ["v1alpha1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["vaultdynamicsecrets", "clustergenerators"]
  validations:
    - expression: >-
        request.resource.resource == 'clustergenerators' && object.spec.kind != 'VaultDynamicSecret'
      message: >-
        VaultDynamicSecret generators are not allowed, including through ClusterGenerators.

---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: deny-vaultdynamicsecret-vap
spec:
  policyName: deny-vaultdynamicsecret-vap
  validationActions: ["Deny"]
```
