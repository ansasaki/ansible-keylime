# keylime_common

Install shared keylime dependencies, create the keylime user/group,
and optionally generate TLS CA certificates.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_install_method` | `package` | `package` (OS repos) or `source` (git) |
| `keylime_version` | `""` | Package version constraint |
| `keylime_tls_dir` | `/var/lib/keylime/cv_ca` | TLS certificate directory |
| `keylime_generate_tls` | `true` | Auto-generate TLS CA and certificates |
| `keylime_config_dir` | `/etc/keylime` | Configuration directory |
| `keylime_data_dir` | `/var/lib/keylime` | Data directory |
| `keylime_user` | `keylime` | Service user |
| `keylime_group` | `keylime` | Service group |
| `keylime_manage_firewall` | `true` | Manage firewalld rules |

## Dependencies

None.

## Example

```yaml
- hosts: all
  roles:
    - role: keylime_common
      vars:
        keylime_generate_tls: true
```
