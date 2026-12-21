---
date: 2026-12-21
tags:
  - kubernetes
  - security
  - Traefik
---

# Security patching Traefik

Traefik had 3 security advisories recently:

* [Unbounded TLS handshake on TCP routers with TLS termination allows stalled connections](https://github.com/traefik/traefik/security/advisories/GHSA-7vpc-68c2-vjw4)
* [Kubernetes Ingress NGINX provider: forged X-Original-URL header bypasses auth-url external authentication](https://github.com/traefik/traefik/security/advisories/GHSA-h7j7-gm2j-mq6j)
* [Compress middleware: unbounded Accept-Encoding parsing allows unauthenticated memory exhaustion](https://github.com/traefik/traefik/security/advisories/GHSA-jh7r-pf92-7jp8)

They are all patched in v3.7.23 or v3.8.3. If you are installing Traefik via Helm make sure you bump the image tag, since the most recent releases doesn't include the patched images.

Our upgrade went smooth and I have no breaking changes to report.
