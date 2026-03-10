# ansible-keylime Modernization Plan

## Current State Assessment

The repository was last updated in September 2023 and has significant issues:

### What Exists
- **Single monolithic role** (`roles/ansible-keylime`) that installs everything on one host
- **Fedora-only** (README says 35, meta says 30/31, CI tests against 31)
- **Source-builds the Rust agent** from git master (no version pinning)
- **Installs Python keylime** via dnf package (for verifier/registrar)
- **Travis CI** — Travis is defunct for open-source projects
- **No service management** — does not start/enable any keylime services
- **No configuration management** — does not touch keylime config files
- **No TLS/certificate setup**
- **No TPM emulator support** — requires hardware TPM
- **Broken Ansible patterns**: `source $HOME/.cargo/env` in a shell task does nothing (doesn't persist across tasks)
- **Hardcoded paths** (`/root/rust-keylime`), no defaults/variables for customization
- **No molecule tests**, no GitHub Actions, no linting in CI
- **No Ansible Galaxy collection structure**

### What's Missing for Production Use
- Role separation (verifier, registrar, and agent can be on different hosts)
- Configuration management (keylime.conf, TLS, IMA)
- Service lifecycle (start, enable, verify health)
- Multi-distro support (RHEL, CentOS Stream, Fedora)
- Software TPM support (for development/testing/demos)
- IMA configuration
- Idempotency (most tasks aren't idempotent)
- Variables/defaults for customization
- Documentation (role variables, examples, requirements)
- Modern CI (GitHub Actions, molecule)

---

## Target Architecture

### Role Separation

Split the monolithic role into focused, composable roles following the
single-responsibility principle:

```
roles/
  keylime_common/          # Shared dependencies, TLS CA, common config
  keylime_verifier/        # Verifier service
  keylime_registrar/       # Registrar service
  keylime_agent/           # Rust agent
  keylime_tpm_emulator/    # swtpm setup (dev/test/demo only)
  keylime_ima/             # IMA kernel configuration
```

Each role is independently usable and has its own defaults, vars, tasks,
handlers, templates, meta, and molecule tests.

### Dependency Graph

```
keylime_common  <──  keylime_verifier
                <──  keylime_registrar
                <──  keylime_agent

keylime_tpm_emulator  (optional, standalone)
keylime_ima           (optional, standalone, agent hosts only)
```

### Playbook Examples

```
playbooks/
  site.yml                 # Full deployment (registrar + verifier + agent)
  server.yml               # Registrar + verifier on same host
  agent.yml                # Agent-only
  demo.yml                 # Demo environment (swtpm + IMA + registrar + verifier + agent)
```

---

## Role Specifications

### `keylime_common`

**Purpose:** Install shared packages, set up TLS CA, distribute certificates.

**Defaults:**
```yaml
keylime_install_method: package     # package | source
keylime_version: ""                 # package version constraint (empty = latest)
keylime_source_repo: https://github.com/keylime/keylime.git
keylime_source_version: master
keylime_tls_dir: /var/lib/keylime/cv_ca
keylime_generate_ca: true           # auto-generate CA if missing
keylime_ca_password: ""             # set for production
keylime_config_dir: /etc/keylime
```

**Tasks:**
1. Install base packages (python3, openssl, tpm2-tools, tpm2-tss)
2. Install keylime Python package (dnf or source)
3. Generate or distribute TLS CA and certificates
4. Create keylime user/group
5. Set directory permissions

**Templates:**
- None (CA generation uses keylime's built-in CA utility)

**Handlers:**
- None (no services in this role)

---

### `keylime_verifier`

**Purpose:** Configure and run the keylime verifier.

The verifier is responsible for continuously verifying agent integrity via
TPM quotes, IMA logs, and measured boot event logs. It runs as an independent
service and can be deployed on a separate host from the registrar.

**Defaults:**
```yaml
keylime_verifier_ip: 0.0.0.0
keylime_verifier_port: 8881
keylime_verifier_tls_dir: "{{ keylime_tls_dir }}"
keylime_verifier_mode: pull         # pull | push
keylime_verifier_num_workers: 0     # 0 = auto (number of CPUs)

# Database
keylime_verifier_db_engine: sqlite  # sqlite | postgresql | mysql
keylime_verifier_db_url: ""         # connection string for non-sqlite

# Service management
keylime_verifier_state: started     # started | stopped
keylime_verifier_enabled: true      # enable at boot

# Registrar connection (verifier needs to query the registrar)
keylime_verifier_registrar_ip: "{{ keylime_registrar_ip | default('127.0.0.1') }}"
keylime_verifier_registrar_port: "{{ keylime_registrar_tls_port | default(8891) }}"
```

**Tasks:**
1. Include `keylime_common`
2. Apply verifier configuration (drop-in snippet in `.conf.d/`)
3. Configure database (run migrations if source install)
4. Open firewall port (firewalld)
5. Start and enable `keylime_verifier` service
6. Wait for service to be healthy (port check)

**Handlers:**
- `restart keylime_verifier`

**Templates:**
- `verifier.conf.j2` — drop-in config snippet

**Dependencies:** `keylime_common`

---

### `keylime_registrar`

**Purpose:** Configure and run the keylime registrar.

The registrar maintains a database of registered agents and their TPM
identity (EK, AIK). It exposes two ports: an HTTP port for agent
self-registration and an HTTPS port for admin/verifier queries. It can
be deployed on a separate host from the verifier.

**Defaults:**
```yaml
keylime_registrar_ip: 0.0.0.0
keylime_registrar_port: 8890        # HTTP (agent registration)
keylime_registrar_tls_port: 8891    # HTTPS (admin/verifier queries)
keylime_registrar_tls_dir: "{{ keylime_tls_dir }}"

# Database
keylime_registrar_db_engine: sqlite # sqlite | postgresql | mysql
keylime_registrar_db_url: ""        # connection string for non-sqlite

# Service management
keylime_registrar_state: started    # started | stopped
keylime_registrar_enabled: true     # enable at boot
```

**Tasks:**
1. Include `keylime_common`
2. Apply registrar configuration (drop-in snippet in `.conf.d/`)
3. Configure database (run migrations if source install)
4. Open firewall ports (firewalld) — both HTTP and HTTPS ports
5. Start and enable `keylime_registrar` service
6. Wait for service to be healthy (port check)

**Handlers:**
- `restart keylime_registrar`

**Templates:**
- `registrar.conf.j2` — drop-in config snippet

**Dependencies:** `keylime_common`

---

### `keylime_agent`

**Purpose:** Install, configure, and run the Rust agent.

**Defaults:**
```yaml
keylime_agent_install_method: package  # package | source
keylime_agent_version: ""
keylime_agent_source_repo: https://github.com/keylime/rust-keylime.git
keylime_agent_source_version: master
keylime_agent_build_dir: /opt/rust-keylime

keylime_agent_uuid: d432fbb3-d2f1-4a97-9ef7-75bd81c00000  # or "hash_ek"
keylime_agent_ip: 0.0.0.0
keylime_agent_port: 9002
keylime_agent_registrar_ip: 127.0.0.1
keylime_agent_registrar_port: 8890
keylime_agent_tpm_ownerpassword: ""
keylime_agent_run_as: keylime:keylime

keylime_agent_state: started
keylime_agent_enabled: true
```

**Tasks:**
1. Install Rust toolchain (only for source builds)
2. Install keylime-agent package (dnf) or build from source
3. Apply agent configuration (template or drop-in snippet)
4. Open firewall port
5. Start and enable `keylime_agent` service
6. Wait for agent registration (optional, query registrar API)

**Handlers:**
- `restart keylime_agent`

**Templates:**
- `agent.conf.j2` — drop-in config snippet

**Dependencies:** `keylime_common` (for TLS certs and base packages)

---

### `keylime_tpm_emulator`

**Purpose:** Install and configure swtpm for development/testing/demos.

**Defaults:**
```yaml
keylime_tpm_emulator_state_dir: /var/lib/swtpm-localca
keylime_tpm_emulator_socket: /var/run/swtpm-sock
keylime_tpm_emulator_method: socket    # socket | chardev
```

**Tasks:**
1. Install swtpm and swtpm-tools
2. Create state directory
3. Initialize TPM state (`swtpm_setup`)
4. Create and start systemd service unit
5. Verify TPM device is accessible

**Templates:**
- `swtpm.service.j2` — systemd unit file

**No dependencies** — standalone role.

---

### `keylime_ima`

**Purpose:** Configure IMA on agent hosts.

**Defaults:**
```yaml
keylime_ima_enabled: true
keylime_ima_policy: tcb             # tcb | custom
keylime_ima_custom_policy_src: ""   # path to custom IMA policy file
keylime_ima_hash: sha256
keylime_ima_appraise: false         # enable IMA appraisal
keylime_ima_kernel_params:
  - ima_policy={{ keylime_ima_policy }}
  - ima_hash={{ keylime_ima_hash }}
keylime_ima_reboot_if_needed: false # auto-reboot to apply kernel params
```

**Tasks:**
1. Install ima-evm-utils
2. Configure kernel boot parameters (grubby or /etc/default/grub)
3. Deploy custom IMA policy if provided
4. Flag reboot needed if kernel params changed
5. Reboot if `keylime_ima_reboot_if_needed` is true

**No dependencies** — standalone role.

---

## Implementation Plan

### Phase 1: Foundation (roles + basic functionality)

1. **Restructure repository**
   - Create the 6-role directory structure
   - Move existing content into appropriate roles
   - Delete `travis/` directory and `.travis.yml`
   - Add `.github/` with issue templates and CI workflows

2. **Implement `keylime_common`**
   - Package installation (dnf for now, apt later)
   - TLS CA generation using keylime's built-in tools
   - User/group creation
   - Defaults with full documentation comments

3. **Implement `keylime_verifier`**
   - Configuration via drop-in snippets in `.conf.d/`
   - Service management (systemd)
   - Health check (wait for port)
   - Firewall rules (firewalld)
   - Handler for restart on config change

4. **Implement `keylime_registrar`**
   - Configuration via drop-in snippets in `.conf.d/`
   - Service management (systemd)
   - Health check (wait for port)
   - Firewall rules for both HTTP and HTTPS ports (firewalld)
   - Handler for restart on config change

5. **Implement `keylime_agent`**
   - Package-based installation (primary path)
   - Source build as alternative (with Rust toolchain management)
   - Configuration via drop-in snippets
   - Service management
   - Registration verification

6. **Implement `keylime_tpm_emulator`**
   - swtpm installation and service setup
   - Idempotent state initialization

7. **Implement `keylime_ima`**
   - Kernel parameter management
   - IMA policy deployment

### Phase 2: Quality & Testing

8. **Add molecule tests for each role**
   - Use `molecule` with podman driver
   - Scenarios: default, source-install, multi-distro
   - Verify: services running, ports listening, config correct
   - Directory structure per role:
     ```
     roles/keylime_verifier/molecule/
       default/
         molecule.yml
         converge.yml
         verify.yml
     ```

9. **Add GitHub Actions CI**
   - Lint: `ansible-lint`, `yamllint`
   - Molecule tests for each role
   - Matrix: Fedora (latest, latest-1), CentOS Stream 10, RHEL 10
   - Integration test: full site.yml playbook

10. **Add ansible-lint configuration**
   - Use current ansible-lint rules (not skip-list workarounds)
   - Fix all lint violations

### Phase 3: Documentation & Polish

11. **Write comprehensive README.md**
    - Project overview and quick start
    - Requirements (Ansible version, target OS)
    - Role descriptions with links to per-role READMEs
    - Example playbooks for common scenarios
    - Variable reference (or link to per-role defaults)
    - Contributing guide
    - License

12. **Per-role README.md** (auto-generated or manually maintained)
    - Role description
    - Requirements
    - Role variables table (name, default, description)
    - Dependencies
    - Example playbook
    - License and author

13. **Example inventory and playbooks**
    ```
    examples/
      inventory/
        hosts.yml.example       # Two-host setup
        single-host.yml.example # All-in-one for dev
      playbooks/
        site.yml
        server.yml
        agent.yml
        demo.yml
    ```

14. **Ansible Galaxy metadata**
    - Update `meta/main.yml` for each role
    - Consider publishing as a collection (`keylime.deploy` namespace)
    - Add `galaxy.yml` for collection structure

### Phase 4: Extended Platform Support

15. **Add RHEL/CentOS Stream support**
    - Conditional package names (some differ between Fedora and RHEL)
    - EPEL repository setup for RHEL
    - Test in CI

16. **Add Debian/Ubuntu support** (stretch goal)
    - apt package installation
    - Different package names
    - Different IMA/grub configuration paths

---

## File Structure (Target)

```
ansible-keylime/
  .github/
    workflows/
      ci.yml                    # Lint + molecule tests
    ISSUE_TEMPLATE/
      bug_report.md
      feature_request.md
  roles/
    keylime_common/
      defaults/main.yml
      tasks/main.yml
      tasks/install_package.yml
      tasks/install_source.yml
      tasks/tls.yml
      handlers/main.yml
      meta/main.yml
      vars/
        Fedora.yml
        RedHat.yml              # RHEL/CentOS
      molecule/
        default/
          molecule.yml
          converge.yml
          verify.yml
      README.md
    keylime_verifier/
      defaults/main.yml
      tasks/main.yml
      handlers/main.yml
      templates/
        verifier.conf.j2
      meta/main.yml
      molecule/
        default/
          molecule.yml
          converge.yml
          verify.yml
      README.md
    keylime_registrar/
      defaults/main.yml
      tasks/main.yml
      handlers/main.yml
      templates/
        registrar.conf.j2
      meta/main.yml
      molecule/
        default/
          molecule.yml
          converge.yml
          verify.yml
      README.md
    keylime_agent/
      defaults/main.yml
      tasks/main.yml
      tasks/install_package.yml
      tasks/install_source.yml
      handlers/main.yml
      templates/
        agent.conf.j2
      meta/main.yml
      molecule/
        default/
          molecule.yml
          converge.yml
          verify.yml
      README.md
    keylime_tpm_emulator/
      defaults/main.yml
      tasks/main.yml
      handlers/main.yml
      templates/
        swtpm.service.j2
      meta/main.yml
      molecule/
        default/
          molecule.yml
          converge.yml
          verify.yml
      README.md
    keylime_ima/
      defaults/main.yml
      tasks/main.yml
      meta/main.yml
      molecule/
        default/
          molecule.yml
          converge.yml
          verify.yml
      README.md
  playbooks/
    site.yml
    server.yml
    agent.yml
    demo.yml
  examples/
    inventory/
      hosts.yml.example
      single-host.yml.example
  galaxy.yml                    # Collection metadata (if publishing as collection)
  requirements.yml              # External role/collection dependencies
  ansible.cfg                   # Project-level ansible config
  .ansible-lint
  .yamllint
  .gitignore
  LICENSE
  MAINTAINERS
  README.md
  CHANGELOG.md
```

---

## Ansible Best Practices Checklist

- [ ] **Role separation**: One role per concern, composable via playbooks
- [ ] **Defaults over vars**: All user-tunable values in `defaults/main.yml` with documentation comments
- [ ] **OS-specific vars**: Use `vars/{{ ansible_os_family }}.yml` loaded via `include_vars`
- [ ] **Handlers for restarts**: Never restart services inline; use `notify` + handlers
- [ ] **Idempotency**: Every task produces no changes on re-run if state hasn't changed
- [ ] **Tags**: All tasks tagged for selective execution (`keylime_install`, `keylime_config`, `keylime_service`)
- [ ] **No `command`/`shell` when module exists**: Use `dnf`, `systemd`, `template`, `copy`, `git`, `firewalld` modules
- [ ] **`changed_when`/`failed_when`**: Set on all `command`/`shell` tasks
- [ ] **FQCN**: Use fully qualified collection names (`ansible.builtin.dnf`, not `dnf`)
- [ ] **No hardcoded paths**: Everything parameterized via defaults
- [ ] **Molecule tests**: Every role has at least a default scenario
- [ ] **Linting**: ansible-lint and yamllint pass clean
- [ ] **Documentation**: README per role with variable tables and examples
- [ ] **Check mode support**: Tasks work with `--check` (dry run)
- [ ] **Become explicit**: `become: true` only where needed, not blanket
- [ ] **No `state: latest`**: Use `state: present` to avoid unintended upgrades (pin versions via variables)

---

## Priority Order

| Priority | Item | Rationale |
|---|---|---|
| P0 | Role restructuring | Everything depends on this |
| P0 | `keylime_common` | Dependency for verifier, registrar, and agent roles |
| P0 | `keylime_verifier` | Core functionality |
| P0 | `keylime_registrar` | Core functionality |
| P0 | `keylime_agent` | Core functionality |
| P1 | `keylime_tpm_emulator` | Needed for demos and testing |
| P1 | `keylime_ima` | Needed for IMA attestation demos |
| P1 | GitHub Actions CI | Quality gate |
| P1 | README + docs | Usability |
| P2 | Molecule tests | Automated verification |
| P2 | Ansible Galaxy / collection | Distribution |
| P3 | RHEL/CentOS support | Broader adoption |
| P3 | Debian/Ubuntu support | Wider audience |

---

## Demo Integration

Once the roles are production-ready, the demo playbooks from `DEMO_PLAN.md`
become simple compositions:

```yaml
# demo.yml - Full demo environment on 2 VMs
- hosts: server
  roles:
    - keylime_tpm_emulator    # swtpm for dev
    - keylime_registrar
    - keylime_verifier

- hosts: agent
  roles:
    - keylime_tpm_emulator
    - keylime_ima
    - keylime_agent
```

The demo-specific scripts (policy generation, tampering, revocation) are
layered on top via a separate `demo_scripts` role or playbook tasks, keeping
the core roles clean and reusable.
