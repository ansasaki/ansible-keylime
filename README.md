# Ansible Keylime

Ansible roles for deploying [Keylime](https://keylime.dev/), an open-source
TPM-based remote attestation system.

## Roles

| Role | Description |
|---|---|
| `keylime_common` | Shared dependencies, TLS CA, user/group setup |
| `keylime_verifier` | Install and configure the keylime verifier service |
| `keylime_registrar` | Install and configure the keylime registrar service |
| `keylime_agent` | Install and configure the keylime Rust agent |
| `keylime_tpm_emulator` | Set up swtpm (software TPM) for development/testing |
| `keylime_ima` | Configure Linux IMA for runtime integrity measurement |

## Requirements

- **Ansible:** >= 2.14
- **Target OS:** Fedora 41+, RHEL 10, CentOS Stream 10
- **Collections:** `ansible.posix` (for `firewalld` module)

Install required collections:

```bash
ansible-galaxy collection install ansible.posix
```

## Quick Start

### Two-Host Production Deployment

1. Copy the example inventory:

```bash
cp examples/inventory/hosts.yml.example inventory/hosts.yml
```

2. Edit `inventory/hosts.yml` with your server and agent hostnames/IPs.

3. Deploy:

```bash
ansible-playbook -i inventory/hosts.yml playbooks/site.yml
```

### Single-Host Development Setup

```bash
ansible-playbook -i examples/inventory/single-host.yml.example playbooks/demo.yml
```

This sets up a software TPM, IMA, and all keylime components on localhost.

## Playbooks

| Playbook | Description |
|---|---|
| `playbooks/site.yml` | Full deployment (registrar + verifier + agent) |
| `playbooks/server.yml` | Registrar + verifier only |
| `playbooks/agent.yml` | Agent only |
| `playbooks/demo.yml` | Full demo environment with swtpm and IMA |

## Configuration

All roles expose configuration through Ansible variables with sensible
defaults. See each role's `defaults/main.yml` for the full list.

### Common Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_install_method` | `package` | Install from OS packages or source |
| `keylime_tls_dir` | `/var/lib/keylime/cv_ca` | TLS certificate directory |
| `keylime_generate_tls` | `true` | Auto-generate TLS CA and certificates |
| `keylime_manage_firewall` | `true` | Manage firewalld rules |

### Verifier Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_verifier_ip` | `127.0.0.1` | Bind address |
| `keylime_verifier_port` | `8881` | Listen port |
| `keylime_verifier_registrar_ip` | `127.0.0.1` | Registrar address |
| `keylime_verifier_mode` | (empty) | Attestation mode: `pull` or `push` |

### Registrar Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_registrar_ip` | `127.0.0.1` | Bind address |
| `keylime_registrar_port` | `8890` | HTTP port (agent registration) |
| `keylime_registrar_tls_port` | `8891` | HTTPS port (admin queries) |
| `keylime_registrar_tpm_identity` | `default` | TPM identity mode |

### Agent Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_agent_ip` | `127.0.0.1` | Bind address |
| `keylime_agent_port` | `9002` | Listen port |
| `keylime_agent_registrar_ip` | `127.0.0.1` | Registrar address |
| `keylime_agent_uuid` | `d432fbb3-...` | Agent UUID (`hash_ek` for EK-derived) |
| `keylime_agent_install_method` | `package` | `package` or `source` |
| `keylime_agent_run_as` | `keylime:tss` | Privilege drop user:group |

## Architecture

The roles are designed to be composable. The verifier and registrar are
separate roles that can be deployed to different hosts or co-located:

```
keylime_common  <──  keylime_verifier
                <──  keylime_registrar
                <──  keylime_agent

keylime_tpm_emulator  (standalone, optional)
keylime_ima           (standalone, optional)
```

### Separate Verifier and Registrar Hosts

```yaml
- hosts: registrar_host
  roles:
    - keylime_registrar

- hosts: verifier_host
  roles:
    - keylime_verifier
  vars:
    keylime_verifier_registrar_ip: "{{ registrar_host_ip }}"
```

## License

Apache 2.0

## Contributing

Pull requests are welcome. Please ensure:

- `ansible-lint` passes with no warnings
- `yamllint` passes
- New variables are documented in `defaults/main.yml`
- Tasks use fully qualified collection names (FQCN)
