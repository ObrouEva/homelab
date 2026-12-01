# Maintenance log

A dated record of updates, new kernels and reboots on the lab. Routine: `sudo apt update && sudo apt full-upgrade` every Monday on the VMs I use that day; reboot only when a new kernel is installed (`uname -r` before / after).

| Date | Machine | What changed | Reboot | Notes |
|---|---|---|---|---|
| 2026-12-01 | `debian-01` (VM 100) | 29 packages upgraded + 1 new: Debian **13.7 → 13.8** (point release). New kernel **6.12.118**. Security fixes for `sudo`, `passwd` / `login.defs`, `openssl`, Kerberos libs; `intel-microcode` | ⏳ Pending | `full-upgrade` (not `upgrade`) was needed to **install** the new kernel package. The `/vmlinuz` symlink moved to 6.12.118 and `/vmlinuz.old` to 6.12.116 (fallback). CPU microcode and the new kernel only load at next boot |
| 2026-11-12 | `ubuntu-01` (VM 101) | 48 packages upgraded after install; `autoremove` removed the ISO's original kernel `7.0.0-30` (319 MB freed) | — | Ubuntu extras seen: phased updates, `needrestart` restarted services automatically, `unattended-upgrades` enabled by default |
| 2026-11-07 | `pve` (Proxmox host) | Repos fixed (enterprise → no-subscription), 212 packages upgraded, kernel 7.0.2 → **7.0.14** | ✅ Done | First update failed with `exit code 100` → `401 Unauthorized` from the enterprise repo (no subscription) |
