# CIS Hardening with Ansible + Approval-Gated AI Gap Review

Homelab project: harden a **Windows 11** and an **Ubuntu 24.04** host toward CIS benchmarks with **Ansible**, and prove every change with **Wazuh SCA** scan results.

**Key design:** an AI config reviewer writes an HTML gap report per host and changes nothing. Each fix is applied only after explicit human approval of that specific gap, then rehearsed (`--check --diff`), applied, re-run for idempotency (`changed=0`), and verified by a Wazuh re-scan.

📄 **Full project report:** [docs/CIS_Hardening_Ansible_Project_Report.pdf](docs/CIS_Hardening_Ansible_Project_Report.pdf)

## Results so far
| Gap | Host | Wazuh check | Before | After |
|---|---|---|---|---|
| GAP-U-001 Disable SSH root login | Ubuntu 24.04 | 35659 | Failed | ✅ Passed |
| GAP-W-002 Turn off LLMNR | Windows 11 | 26193 | Failed | ✅ Passed |

Baseline: Windows 11 **26%** (123 passed / 350 failed) · Ubuntu **50%** (119 passed / 118 failed)

## Tools
Proxmox VE · Wazuh 4.14 (SCA) · Ansible (ansible.windows, community.windows) · Ansible Vault · WinRM over HTTPS · OpenSSH · Git

## Repository layout
| Path | Contents |
|---|---|
| `inventory/hosts.yml` | Target hosts (Linux over SSH, Windows over WinRM HTTPS) |
| `gap-*.yml` | One playbook per approved gap |
| `docs/` | Project report and evidence screenshots |

Secrets are stored in Ansible Vault and excluded from this repository.

## Evidence
![Ubuntu check 35659 passed](docs/screenshots/08-wazuh-ubuntu-35659-passed.png)
![Windows check 26193 passed](docs/screenshots/07-wazuh-win11-26193-passed.png)
