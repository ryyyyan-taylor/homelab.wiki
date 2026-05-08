# cert-manager

| | |
|---|---|
| Version | v1.16.1 |
| Namespace | `cert-manager` |
| Helm repo | `https://charts.jetstack.io` |
| ClusterIssuers | `letsencrypt-staging`, `letsencrypt-prod` |
| Challenge type | DNS-01 via Cloudflare API token |
| Cloudflare token secret | `cert-manager/cloudflare-api-token` (SOPS: `cert-manager-config/cloudflare-token.sops.yaml`) |
| Wildcard cert | `*.lab.ryantaylor.tech` — Secret `traefik/wildcard-lab-ryantaylor-tech-tls` |

## Known Gotchas

**Cloudflare dual-SAN bug (v1.16)**

If a cert has two SANs sharing the same `_acme-challenge` DNS name, the DELETE call fails with an empty zone ID. Fix: wildcard cert covers only `*.lab.ryantaylor.tech` (no apex SAN).

If renewal gets stuck:
```bash
kubectl -n traefik delete certificaterequest <name>
```

**Apex cert**

The apex domain (`lab.ryantaylor.tech`) is not covered by the wildcard. The [Homepage](App-Homepage) app has its own `Certificate` resource in the `homepage` namespace (`apex-lab-tls`) with `tls.secretName: apex-lab-tls` in its IngressRoute.
