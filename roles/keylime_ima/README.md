# keylime_ima

Configure Linux IMA (Integrity Measurement Architecture) for keylime
runtime attestation.

Manages kernel boot parameters via `grubby` and optionally deploys a
custom IMA policy. A reboot is required for kernel parameter changes to
take effect.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `keylime_ima_policy` | `tcb` | IMA policy (`tcb` or `custom`) |
| `keylime_ima_custom_policy_src` | `""` | Path to custom IMA policy file |
| `keylime_ima_hash` | `sha256` | IMA hash algorithm |
| `keylime_ima_appraise` | `false` | Enable IMA appraisal |
| `keylime_ima_kernel_params` | (computed) | Kernel boot parameters |
| `keylime_ima_extra_kernel_params` | `[]` | Additional kernel parameters |
| `keylime_ima_reboot_if_needed` | `false` | Auto-reboot on parameter change |

## Dependencies

None.

## Example

```yaml
- hosts: agents
  roles:
    - role: keylime_ima
      vars:
        keylime_ima_hash: sha256
        keylime_ima_reboot_if_needed: true
```
