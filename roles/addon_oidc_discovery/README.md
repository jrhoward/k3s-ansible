# addon_oidc_discovery

Lets anonymous clients read the service account issuer's discovery documents, `/.well-known/openid-configuration` and `/openid/v1/jwks`, and nothing else. A verifier inside the cluster, such as an Envoy `jwt_authn` filter, can then fetch the public keys live and follow key rotation, rather than keep a copy of the JWKS.

K3s runs the API server with `--anonymous-auth=false`, so these paths normally return 401 to a client without credentials, and only service accounts are bound to `system:service-account-issuer-discovery`. Envoy's remote JWKS fetch can't send credentials.

## What uses it

Only Agent Router in the lab repo (`home-lab-platform/manifests/agent-router/auth.yaml`). Its Envoy `jwt_authn` filter fetches the JWKS to check the agents' tokens: projected, audience `agent-router`, 600 s (`charts/zeroclaw`). There's no TokenReview, so a token can't be revoked; to cut an agent off, remove it from the allowlist.

**Not AWS.** Nothing federates these tokens to AWS: there's no IAM OIDC provider and no `AssumeRoleWithWebIdentity` (IRSA). AWS access uses IAM Roles Anywhere with X.509 certificates (the lab repo's `pki/README.md`).

## Usage

```yaml
k3s_cluster:
  vars:
    addon_oidc_discovery_enabled: true
```

```bash
ansible-playbook playbooks/addons.yml -i inventory.yml
```

Then point the verifier at `https://kubernetes.default.svc.cluster.local/openid/v1/jwks`, trusting the cluster CA (the `kube-root-ca.crt` ConfigMap in every namespace). A network policy that allows the traffic should match the `kubernetes` Service in `default`, not an address.

## What it does

1. Writes a structured `AuthenticationConfiguration` (`apiserver.config.k8s.io/v1`) whose `anonymous` section is enabled only for `addon_oidc_discovery_paths`.
2. Adds `--authentication-config` to the API server through a drop-in, `/etc/rancher/k3s/config.yaml.d/addon-oidc-discovery.yaml`. Upstream's roles write only `config.yaml`, so they leave it alone. The directory is `0755` and the drop-in `0644`, as upstream's `config.yaml` is, because every `k3s` and `kubectl` command reads `config.yaml.d`, even as a normal user (the completion in `~/.bashrc` included), and exits if it can't. The drop-in holds only a path, and the config it names is `0600`. With that flag set, K3s stops passing `--anonymous-auth=false` and logs "Not setting kube-apiserver 'anonymous-auth' flag due to user-provided 'authentication-config' file".
3. Restarts K3s if either file changed and waits for `/readyz`. It runs on servers only, one at a time.
4. Binds `system:service-account-issuer-discovery` to `system:unauthenticated` through a K3s manifest, `addon-oidc-discovery.yaml`. The conditions let an anonymous request through authentication, and the binding is what lets RBAC allow it.

Tested on K3s v1.36.6. Anonymously, the two paths return 200, and every other path (including `/version` and `/livez`) still returns 401.

## Variables

| Variable | Default | Notes |
| --- | --- | --- |
| `addon_oidc_discovery_enabled` | `false` | Turns the role on. It acts only on the `server` group. |
| `addon_oidc_discovery_paths` | the two discovery paths | The only paths anonymous requests may reach. |

## Limits

- It owns the API server's `--authentication-config`. A cluster that already uses one, for example for an external OIDC provider, has to merge that config into this template instead.
- The keys are public, but the API server port is reachable from wherever 6443 is. Anyone who can reach it can read the issuer and keys, which is what discovery is meant for.
- Disabling the role doesn't undo it. Remove the drop-in and the config file, restart K3s, and delete the `oidc-discovery-anonymous` ClusterRoleBinding and its manifest.
- `reset.yml` removes it with the rest of `/etc/rancher/k3s`.
