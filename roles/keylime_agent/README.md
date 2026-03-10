# keylime_agent

Install and configure the keylime Rust agent.

Supports installation from OS packages (default) or building from source.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_agent_install_method` | `package` | `package` or `source` |
| `keylime_agent_version` | `""` | Package version constraint |
| `keylime_agent_uuid` | `d432fbb3-...` | Agent UUID (`hash_ek` for EK-derived) |
| `keylime_agent_ip` | `127.0.0.1` | Bind address |
| `keylime_agent_port` | `9002` | Listen port |
| `keylime_agent_contact_ip` | (same as ip) | Address verifier uses to reach agent |
| `keylime_agent_registrar_ip` | `127.0.0.1` | Registrar address |
| `keylime_agent_registrar_port` | `8890` | Registrar port |
| `keylime_agent_enable_mtls` | `true` | Enable mTLS |
| `keylime_agent_run_as` | `keylime:tss` | Privilege drop user:group |
| `keylime_agent_tpm_hash_alg` | `sha256` | TPM hash algorithm |
| `keylime_agent_tpm_encryption_alg` | `rsa` | TPM encryption algorithm |
| `keylime_agent_tpm_signing_alg` | `rsassa` | TPM signing algorithm |
| `keylime_agent_enable_iak_idevid` | `false` | Enable IDevID/IAK |
| `keylime_agent_state` | `started` | Service state |
| `keylime_agent_enabled` | `true` | Enable at boot |
| `keylime_agent_extra_config` | `{}` | Additional config key-value pairs |

### Source Build Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_agent_source_repo` | `https://github.com/keylime/rust-keylime.git` | Git repository |
| `keylime_agent_source_version` | `master` | Git ref (branch/tag/commit) |
| `keylime_agent_build_dir` | `/opt/rust-keylime` | Build directory |

## Dependencies

- `keylime_common`

## Example

```yaml
- hosts: agents
  roles:
    - role: keylime_agent
      vars:
        keylime_agent_registrar_ip: "192.168.1.10"
        keylime_agent_ip: "0.0.0.0"
        keylime_agent_contact_ip: "{{ ansible_default_ipv4.address }}"
        keylime_agent_uuid: hash_ek
```
