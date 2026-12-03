# addon_audit

Turns on Kubernetes API auditing on each server. The API server writes JSON events to `/var/log/kubernetes/audit/audit.log`, where a node log collector can pick them up. The lab repo's Fluent Bit ships them to VictoriaLogs.

## Usage

```yaml
k3s_cluster:
  vars:
    addon_audit_enabled: true
```

```bash
ansible-playbook playbooks/addons.yml -i inventory.yml
```

## What it does

1. Writes the audit policy to `/etc/rancher/k3s/addon-audit-policy.yaml` (`0600`).
2. Adds `audit-policy-file`, `audit-log-path` and rotation flags to the API server through a drop-in, `/etc/rancher/k3s/config.yaml.d/addon-audit.yaml`. It uses `kube-apiserver-arg+`, so it adds to other drop-ins, such as `addon_oidc_discovery`'s, rather than replacing them.
3. Restarts K3s if either file changed, and waits for `/readyz`. It runs on servers one at a time, in the same play as `addon_oidc_discovery`.

## What it logs

The policy (`templates/audit-policy.yaml.j2`) logs every request at `Metadata` level by default: user, groups, verb, object, source IP, response code and timing, with no request or response bodies. It keeps service account token activity end to end:

| Activity | Level | What shows it |
|---|---|---|
| Token issued (`TokenRequest`, `serviceaccounts/token` `create`) | `Request` | `requestObject.spec.audiences`, `expirationSeconds`, `boundObjectRef`, and the token's JTI in annotation `authentication.kubernetes.io/issued-credential-id` |
| Token used | `Metadata` | `user.username: system:serviceaccount:<ns>:<name>`, and `user.extra` with `authentication.kubernetes.io/credential-id` (the same JTI), `pod-name` and `node-name` |
| Token reviewed (`tokenreviews`) | `Metadata` | The request body is the token, so it isn't logged |
| Issuer discovery and JWKS fetches | `Metadata` | `requestURI` `/.well-known/openid-configuration` or `/openid/v1/jwks` |

`TokenRequest` is logged at `Request` and never `RequestResponse`, because the response holds the token.

It drops:
- `get`, `list` and `watch` by the kubelets and by the certificate users `system:kube-proxy`, `system:kube-scheduler` and `system:kube-controller-manager`;
- lease renewals (`get`, `update`, `patch`; creating or deleting a lease is still logged);
- Events;
- `/healthz`, `/livez`, `/readyz` and `/version`.

Service account requests are never dropped, `kube-system`'s included.

Tokens checked outside the API server, for example by an Envoy `jwt_authn` filter against the cached JWKS, aren't in this log. Only the JWKS fetches are.

## Variables

| Variable | Default | Notes |
| --- | --- | --- |
| `addon_audit_enabled` | `false` | Turns the role on. It acts only on the `server` group. |
| `addon_audit_log_maxsize` | `100` | MB per file before rotation. |
| `addon_audit_log_maxbackup` | `3` | Rotated files kept. |
| `addon_audit_log_maxage` | `2` | Days a rotated file is kept. |

## Limits

- The file on the node is a buffer of up to about 400 MB. Keep the history in the log store.
- Disabling the role doesn't undo it. Remove the drop-in and the policy, then restart K3s.
- `reset.yml` removes the config with the rest of `/etc/rancher/k3s`. The logs in `/var/log/kubernetes/audit` stay.
