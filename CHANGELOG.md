# Changelog

## [0.1.0] - 2026-06-21
### Added
- Initial release: `proxmox` skill packaged as a Claude Code plugin + `3shn-proxmox` marketplace.
- `SKILL.md`: hybrid advise/execute model, safety guardrails (confirm-before-destroy, back up
  first, never shrink a disk, respect quorum), the `/etc/pve` mental model, and a routing table.
- 13 domain references: VMs (`qm`), containers (`pct`), storage (`pvesm`), Ceph, backup
  (`vzdump`/PBS), cluster (`pvecm`), HA + replication, networking, firewall, users (`pveum`),
  REST API (`pvesh`), performance tuning, troubleshooting.
- `scripts/pve-preflight.sh`: read-only host orientation (version, quorum, storages, guests,
  next free VMID).
- Notes the PVE 9 `snapshot-as-volume-chain` technology preview in the storage references.
