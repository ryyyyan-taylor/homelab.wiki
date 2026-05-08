# Rebuild Guide

Steps to rebuild the cluster from scratch. ArgoCD handles everything after step 4 via sync waves.

## Steps

1. **Provision Talos VMs** via Terraform
   ```bash
   cd terraform/
   terraform apply
   ```

2. **Apply Talos config**
   ```bash
   talosctl apply-config --nodes 10.0.1.200 --file kubernetes/talos/talos-cp-200.yaml
   talosctl apply-config --nodes 10.0.1.201 --file kubernetes/talos/talos-wk-201.yaml
   talosctl apply-config --nodes 10.0.1.202 --file kubernetes/talos/talos-wk-202.yaml
   talosctl bootstrap --nodes 10.0.1.200
   ```

3. **Import age private key into cluster**
   ```bash
   kubectl -n argocd create secret generic ksops-age-key \
     --from-file=keys.txt=~/.config/sops/age/keys.txt
   ```

4. **Bootstrap ArgoCD**
   ```bash
   kubectl apply -f kubernetes/bootstrap/
   ```

5. **ArgoCD syncs everything automatically** in wave order (see [Platform Overview](Platform-Overview))

## Post-Bootstrap One-Time Steps

- **ntfy**: create admin user + publisher token (see [ntfy](App-ntfy))
- **Uptime Kuma**: set admin account on first visit
- **Pi-hole wildcard DNS**: verify `address=/.lab.ryantaylor.tech/10.0.1.210` is set (see [LXC: Pi-hole](LXC-Pi-hole))
