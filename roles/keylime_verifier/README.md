# keylime_verifier

Install and configure the keylime verifier service.

The verifier continuously verifies agent integrity via TPM quotes,
IMA measurement lists, and measured boot event logs.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_verifier_ip` | `127.0.0.1` | Bind address |
| `keylime_verifier_port` | `8881` | Listen port |
| `keylime_verifier_registrar_ip` | `127.0.0.1` | Registrar address |
| `keylime_verifier_registrar_port` | `8891` | Registrar HTTPS port |
| `keylime_verifier_tls_dir` | `generate` | TLS directory (`generate` or path) |
| `keylime_verifier_database_url` | `sqlite` | Database URL |
| `keylime_verifier_auto_migrate_db` | `true` | Auto-migrate DB schema |
| `keylime_verifier_num_workers` | `0` | Workers (0 = auto) |
| `keylime_verifier_mode` | `""` | Attestation mode (`pull` or `push`) |
| `keylime_verifier_enable_agent_mtls` | `true` | Enable agent mTLS |
| `keylime_verifier_revocation_notifications` | `['agent']` | Notification methods |
| `keylime_verifier_webhook_url` | `""` | Webhook URL for revocations |
| `keylime_verifier_measured_boot_policy_name` | `accept-all` | Boot policy |
| `keylime_verifier_state` | `started` | Service state |
| `keylime_verifier_enabled` | `true` | Enable at boot |
| `keylime_verifier_extra_config` | `{}` | Additional config key-value pairs |

## Dependencies

- `keylime_common`

## Example

```yaml
- hosts: verifier
  roles:
    - role: keylime_verifier
      vars:
        keylime_verifier_ip: "0.0.0.0"
        keylime_verifier_registrar_ip: "192.168.1.10"
```
