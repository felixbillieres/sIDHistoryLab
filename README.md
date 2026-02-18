# sIDHistoryLab

Automated Active Directory lab for testing [pySIDHistory](https://github.com/felixbillieres/pySIDHistory) — the first Python tool for remote SID History injection via `IDL_DRSAddSidHistory`.

Deploys **2 Windows Server 2019 Domain Controllers** across **2 forests** with a **bidirectional forest trust** and SID History enabled, fully provisioned for `DRSAddSidHistory` (opnum 20) testing.

## Prerequisites

| Software | Version |
|----------|---------|
| [VirtualBox](https://www.virtualbox.org/) | 6.1+ |
| [Vagrant](https://www.vagrantup.com/) | 2.3+ |

| Resource | Minimum |
|----------|---------|
| RAM | ~4.5 GB |
| Disk | ~40 GB |

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 Host (attackbox)                         │
│                 192.168.56.1                             │
└─────────┬──────────────────────────────┬────────────────┘
          │    VirtualBox Host-Only       │
          │    192.168.56.0/24            │
          │                              │
   ┌──────┴──────┐               ┌───────┴─────┐
   │     DC1     │  Forest Trust │     DC2     │
   │ lab1.local  │◄────────────►│ lab2.local  │
   │ 192.168.56.10│  Bidirectional│ 192.168.56.11│
   │ 2.5 GB RAM  │  SID History  │ 2 GB RAM    │
   └─────────────┘   Enabled     └─────────────┘
```

## Quick Start

```bash
git clone https://github.com/felixbillieres/sIDHistoryLab.git
cd sIDHistoryLab

# Step 1: Deploy DC1 (lab1.local) — ~15 min
vagrant up dc1

# Step 2: Deploy DC2 (lab2.local) — ~15 min
vagrant up dc2

# Step 3: Establish the forest trust
vagrant winrm dc1 -c "powershell -File C:\vagrant\scripts\setup-trust.ps1"

# Step 4: Enable auditing + create audit groups
./rollback.sh --all
```

### Host Configuration

Add the following to `/etc/hosts`:

```
192.168.56.10  dc1.lab1.local  lab1.local
192.168.56.11  dc2.lab2.local  lab2.local
```

## Credentials

### Forest 1 — lab1.local (DC1)

| User | Password | Role |
|------|----------|------|
| `da-admin` | `Password123!` | Domain Admin |
| `user1` | `Password123!` | Standard user (injection target) |
| `user2` | `Password123!` | Standard user |
| `svc-backup` | `Password123!` | Service account |
| `helpdesk` | `Password123!` | Helpdesk operator |
| `administrator` | `vagrant` | Built-in Admin |

### Forest 2 — lab2.local (DC2)

| User | Password | Role |
|------|----------|------|
| `da-admin2` | `Password123!` | Domain Admin |
| `target-user` | `Password123!` | Standard user |
| `migrate-user` | `Password123!` | Simulated migration user |
| `svc-sql` | `Password123!` | SQL service account |
| `administrator` | `vagrant` | Built-in Admin |

## What Gets Provisioned

Each DC goes through two provisioning phases:

### Phase 1 — AD DS Installation (`dc*-install.ps1`)
- Static IP configuration
- AD DS role installation
- Forest promotion (functional level: Windows Server 2016)
- Automatic reboot

### Phase 2 — Configuration (`dc*-configure.ps1`)
- Firewall rules (LDAP, Kerberos, RPC, SMB, DNS)
- OUs, users, and security groups
- DNS conditional forwarders (cross-forest resolution)
- Audit policies (`Account Management` — success + failure)
- `TcpipClientSupport` registry key (required for DRSAddSidHistory over TCP)
- SID History audit groups (`LAB1$$$`, `LAB2$$$`)

### Phase 3 — Trust (`setup-trust.ps1`)
- Bidirectional forest trust via `netdom` (fallback: .NET API)
- SID filtering relaxed (`/enablesidhistory:yes`)
- Test sIDHistory entry injected on `helpdesk` for audit testing

## Testing with pySIDHistory

```bash
# Install the tool
git clone https://github.com/felixbillieres/pySIDHistory.git
cd pySIDHistory
pip install -r requirements.txt

# Cross-forest DRSUAPI injection
python3 sidhistory.py -d lab1.local -u da-admin -p 'Password123!' --dc-ip 192.168.56.10 \
    --target user1 --source-user da-admin2 --source-domain lab2.local \
    --src-username da-admin2 --src-password 'Password123!' --src-domain lab2.local

# Verify injection
python3 sidhistory.py -d lab1.local -u da-admin -p 'Password123!' --dc-ip 192.168.56.10 \
    --query user1

# Domain-wide audit
python3 sidhistory.py -d lab1.local -u da-admin -p 'Password123!' --dc-ip 192.168.56.10 \
    --audit

# Enumerate trusts
python3 sidhistory.py -d lab1.local -u da-admin -p 'Password123!' --dc-ip 192.168.56.10 \
    --enum-trusts
```

## Lab Management

```bash
# Access DCs via WinRM
vagrant winrm dc1
vagrant winrm dc2

# Stop lab (preserves state)
vagrant halt

# Resume lab
vagrant up

# Full rollback (clear all sIDHistory + re-enable prerequisites)
./rollback.sh --all

# Destroy and rebuild from scratch
vagrant destroy -f && vagrant up dc1 && vagrant up dc2
```

## DRSAddSidHistory Prerequisites

The lab automatically provisions all prerequisites for `IDL_DRSAddSidHistory` (MS-DRSR opnum 20):

| Requirement | How It's Configured |
|---|---|
| Cross-forest trust | Bidirectional forest trust between `lab1.local` and `lab2.local` |
| SID History enabled | `TREAT_AS_EXTERNAL` flag set on trust |
| DNS resolution | Conditional forwarders on both DCs |
| Firewall | Ports 389, 636, 88, 135, 445, 53, 49152-65535 opened |
| `TcpipClientSupport` | Registry key set to `1` on both DCs |
| Auditing | Account Management auditing enabled (success + failure) |
| Audit groups | `LAB1$$$` and `LAB2$$$` local groups on both DCs |

## Troubleshooting

### Vagrant hangs after DC reboot

AD DS promotion triggers a reboot which may cause Vagrant to lose the WinRM session. If it hangs for more than 15 minutes:

1. `Ctrl+C` the Vagrant process
2. Wait for the VM to finish rebooting (check VirtualBox GUI)
3. Re-run provisioning: `vagrant provision dc1 --provision-with configure-ad`

### Shell `!` escaping

`Password123!` may be mangled by bash/zsh history expansion. Always quote passwords with single quotes or disable history expansion with `set +H`.

### Trust creation fails

- Ensure both DCs are fully booted and DNS is working: `nslookup lab2.local 192.168.56.10`
- If `netdom` fails, the script falls back to `.NET Forest.CreateTrustRelationship()`
- Verify trust status: `python3 sidhistory.py -d lab1.local -u da-admin -p 'Password123!' --dc-ip 192.168.56.10 --enum-trusts`

### DRSAddSidHistory error codes

| Error | Meaning | Fix |
|-------|---------|-----|
| 8534 | Source and destination in same forest | Use cross-forest source domain |
| 8536 | Destination auditing not enabled | `./rollback.sh --all` |
| 8552 | Source auditing not enabled | `./rollback.sh --all` |
| 5 | Access denied | Provide source domain credentials |
| 1376 | Audit group missing | `./rollback.sh --all` |

## Related

- [pySIDHistory](https://github.com/felixbillieres/pySIDHistory) — The tool this lab is built for
- [MS-DRSR: IDL_DRSAddSidHistory (Opnum 20)](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/376230a5-d806-4ae5-970a-f6243ee193c8)
- [MITRE ATT&CK T1134.005 — SID-History Injection](https://attack.mitre.org/techniques/T1134/005/)

## License

MIT

## Author

**Felix Billieres (Elliot Belt)**
