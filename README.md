# ans

Ansible playbooks for testing and basic Linux system administration, mainly targeting Fedora hosts.

## Playbooks

- `ping.yaml` — checks connectivity to Google DNS (8.8.8.8)
- `diskspace.yaml` — reports disk usage and flags filesystems with less than 5 GB free
- `dnfupdate.yaml` / `update.yml` — updates all packages with dnf
- `local.yml` — test playbook targeting `my_servers`
- `test.yml` — scratch/test playbook
- `collections/` — Ansible collections used by the playbooks

## Usage

```bash
ansible-playbook -i <inventory> ping.yaml
```
