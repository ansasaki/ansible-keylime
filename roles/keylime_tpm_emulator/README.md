# keylime_tpm_emulator

Install and configure swtpm (software TPM 2.0 emulator) for development,
testing, and demonstrations.

**Do not use in production.** This role is for environments without a
hardware TPM.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_tpm_emulator_state_dir` | `/var/lib/swtpm-localca` | TPM state directory |
| `keylime_tpm_emulator_tpm_version` | `2` | TPM version to emulate |
| `keylime_tpm_emulator_state` | `started` | Service state |
| `keylime_tpm_emulator_enabled` | `true` | Enable at boot |

## Dependencies

None.

## Example

```yaml
- hosts: dev_machines
  roles:
    - keylime_tpm_emulator
```
