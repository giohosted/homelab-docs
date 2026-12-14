root@pve-prod-01:~# echo "=== Observer ACL assignments ==="
pveum acl list | grep observer

echo "=== Effective API token permissions ==="
for node in pve-prod-01 pve-prod-02 pve-prod-03; do
    echo "--- $node ---"
    pveum user token permissions observer@pve proxmox-mcp --path "/nodes/$node"
done
=== Observer ACL assignments ===
│ /      │ PVEAuditor     │ user │ observer@pve  │ 1         │
│ /nodes │ PVEAuditor     │ user │ observer@pve  │ 1         │
│ /nodes │ ObserverSyslog │ user │ observer@pve  │ 1         │
=== Effective API token permissions ===
--- pve-prod-01 ---
┌────────────────────┬─────────────────────────┐
│ ACL path           │ Permissions             │
╞════════════════════╪═════════════════════════╡
│ /nodes/pve-prod-01 │ Datastore.Audit (*)     │
│                    │ Mapping.Audit (*)       │
│                    │ Pool.Audit (*)          │
│                    │ SDN.Audit (*)           │
│                    │ Sys.Audit (*)           │
│                    │ Sys.Syslog (*)          │
│                    │ VM.Audit (*)            │
│                    │ VM.GuestAgent.Audit (*) │
└────────────────────┴─────────────────────────┘
Permissions marked with '(*)' have the 'propagate' flag set.
--- pve-prod-02 ---
┌────────────────────┬─────────────────────────┐
│ ACL path           │ Permissions             │
╞════════════════════╪═════════════════════════╡
│ /nodes/pve-prod-02 │ Datastore.Audit (*)     │
│                    │ Mapping.Audit (*)       │
│                    │ Pool.Audit (*)          │
│                    │ SDN.Audit (*)           │
│                    │ Sys.Audit (*)           │
│                    │ Sys.Syslog (*)          │
│                    │ VM.Audit (*)            │
│                    │ VM.GuestAgent.Audit (*) │
└────────────────────┴─────────────────────────┘
Permissions marked with '(*)' have the 'propagate' flag set.
--- pve-prod-03 ---
┌────────────────────┬─────────────────────────┐
│ ACL path           │ Permissions             │
╞════════════════════╪═════════════════════════╡
│ /nodes/pve-prod-03 │ Datastore.Audit (*)     │
│                    │ Mapping.Audit (*)       │
│                    │ Pool.Audit (*)          │
│                    │ SDN.Audit (*)           │
│                    │ Sys.Audit (*)           │
│                    │ Sys.Syslog (*)          │
│                    │ VM.Audit (*)            │
│                    │ VM.GuestAgent.Audit (*) │
└────────────────────┴─────────────────────────┘
Permissions marked with '(*)' have the 'propagate' flag set.
root@pve-prod-01:~# 