# DF-001 — Disk Forensics Training Image

## Exercise overview
Hands-on digital-forensics exercise using an artificial training disk image in the dedicated CyberOps-Lab Ubuntu environment.

## Evidence and environment
- Workspace: `/home/cyberops/CyberOps-Forensics/`
- Image: `evidence/DF-001-training-disk.img`
- Image size: 128 MiB.
- Partition layout: GPT; ext4 partition recorded from sector 2048 through sector 262110.

## Tools recorded
`mmls`, `fsstat`, `fls`, `istat`, and `icat` (Sleuth Kit).

## Recorded findings
- `docs/report.txt`: inode 14, 51 bytes.
- `logs/system.log`: inode 15, 94 bytes.
- Extracted report SHA-256: `ea124b9e6231d67d5ca96ad8945c0992346ef6a4818eb52ffa7abaf4e6aff0ec`.

## Evidence boundary
The disk image was an artificial training image, not evidence from a real incident.
