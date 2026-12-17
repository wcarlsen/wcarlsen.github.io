---
date: 2026-12-17
tags:
  - kubernetes
  - security
  - keda
---

# Security patching KEDA

KEDA announced on the 16th of December 2026 a security patch release 2.21.2, find it [here](https://kedify.io/resources/blog/keda-2-21-2-security-release/). Basically KEDA up to 2.21.1 contains a bug that allows the keda-operator `ServiceAccount` token to be exfiltrated through the `ScaledObject` resource. They encourage upgrading to the patched version as soon as possible.

Luckily we use Renovate and it had already created a PR with an upgrade for security patch and provided release notes. Unfortunately the release notes did contain some breaking changes, that required investigations. Again KEDA team provided us with the information needed for the investigation see [here](https://keda.sh/docs/2.21/migration/). Luckily for us we were really only impacted by the changes to Azure Pipelines in-flight jobs, `scaleOnInFlight` which now defaults to `true` and will in certain combinations with scaling strategy change behavior causing either under or over provisioning.

Thanks to the KEDA team for swiftly patching this and providing at least for us a smooth transition.
