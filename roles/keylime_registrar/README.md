# keylime_registrar

Install and configure the keylime registrar service.

The registrar maintains a database of registered agents and their TPM
identities. It exposes two ports: HTTP for agent self-registration and
HTTPS for admin/verifier queries.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_registrar_ip` | `127.0.0.1` | Bind address |
| `keylime_registrar_port` | `8890` | HTTP port (agent registration) |
| `keylime_registrar_tls_port` | `8891` | HTTPS port (admin queries) |
| `keylime_registrar_tls_dir` | `default` | TLS directory |
| `keylime_registrar_database_url` | `sqlite` | Database URL |
| `keylime_registrar_auto_migrate_db` | `true` | Auto-migrate DB schema |
| `keylime_registrar_tpm_identity` | `default` | TPM identity mode |
| `keylime_registrar_state` | `started` | Service state |
| `keylime_registrar_enabled` | `true` | Enable at boot |
| `keylime_registrar_extra_config` | `{}` | Additional config key-value pairs |

## Dependencies

- `keylime_common`

## Example

```yaml
- hosts: registrar
  roles:
    - role: keylime_registrar
      vars:
        keylime_registrar_ip: "0.0.0.0"
        keylime_registrar_tpm_identity: iak_idevid
```
