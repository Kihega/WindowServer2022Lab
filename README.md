# Windows Server 2022 AD DC Lab — with Ubuntu Server + Ubuntu Client

## Topology

```
VirtualBox Host-Only / Internal Network: 10.10.10.0/24
┌─────────────────────────────────────────────┐
│  DC01  - Windows Server 2022                 │
│          10.10.10.10  (static)               │
│          AD DS, DNS, (optional DHCP)         │
│          Domain: lab.local                   │
│                                               │
│  SRV01 - Ubuntu Server 22.04/24.04            │
│          10.10.10.20 (static or DHCP)        │
│          domain-joined via realmd/sssd       │
│                                               │
│  CLI01 - Ubuntu Desktop/Client                │
│          10.10.10.30 (DHCP)                  │
│          domain-joined, login as domain user │
└─────────────────────────────────────────────┘
```

Use **two networks** per VM if you want internet access for updates:
- Adapter 1: NAT (internet, for `apt`/Windows Update)
- Adapter 2: Internal Network `labnet` (the domain traffic — this is the one that matters)

Keep DNS and AD traffic entirely on `labnet` so the lab is self-contained and reproducible.

---

## Session 1 — Build the Windows Server 2022 VM

1. Download the eval ISO: Microsoft Evaluation Center → "Windows Server 2022".
2. VirtualBox → New VM:
   - Type: Microsoft Windows / Version: Windows Server 2022 (64-bit)
   - RAM: 4096 MB minimum (8192 MB if host allows)
   - CPU: 2 cores
   - Disk: 60 GB, dynamically allocated, VDI
3. Settings → System → Enable EFI only if you want Secure Boot testing (not required).
4. Settings → Network:
   - Adapter 1: NAT
   - Adapter 2: Internal Network, name it `labnet`
5. Attach the ISO, boot, install **Standard/Datacenter (Desktop Experience)** so you have a GUI for the first few sessions.
6. Set the local Administrator password.

**Document in repo:** screenshot of VM settings + first boot to desktop.

---

## Session 2 — Base Windows Server configuration

1. Rename the computer: `DC01` (Settings → System → About → Rename).
2. Set a static IP on the `labnet` adapter:
   - IP: `10.10.10.10`
   - Subnet: `255.255.255.0`
   - Default gateway: leave blank (internal network, no router)
   - Preferred DNS: `127.0.0.1` (it will be its own DNS server after promotion)
3. Disable IPv6 on the `labnet` adapter if you want a cleaner log output (optional).
4. Install all Windows Updates on the NAT adapter, then reboot.
5. Enable Remote Desktop if you'll manage it headless later.

---

## Session 3 — Install AD DS and promote to Domain Controller

PowerShell (run as Administrator):

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Import-Module ADDSDeployment
Install-ADDSForest `
  -DomainName "lab.local" `
  -DomainNetbiosName "LAB" `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "YourDSRMPassword1!" -AsPlainText -Force) `
  -Force:$true
```

The server reboots automatically. After reboot you now have:
- AD DS running, forest/domain `lab.local`
- DNS Server role installed and authoritative for `lab.local`

Verify:
```powershell
Get-ADDomain
Get-ADForest
nslookup lab.local
```

**Document in repo:** paste `Get-ADDomain` output, screenshot of Server Manager roles.

---

## Session 4 — Create OUs, users, and groups

```powershell
New-ADOrganizationalUnit -Name "LabUsers" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "LabComputers" -Path "DC=lab,DC=local"

New-ADUser -Name "Alice Test" -SamAccountName "alice" `
  -UserPrincipalName "alice@lab.local" `
  -Path "OU=LabUsers,DC=lab,DC=local" `
  -AccountPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
  -Enabled $true
```

This `alice` account is what you'll log into the Ubuntu client with later.

---

## Session 5 — (Optional) DHCP role

Only needed if you want Ubuntu clients to get addresses automatically instead of static IPs.

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerv4Scope -Name "LabScope" -StartRange 10.10.10.100 -EndRange 10.10.10.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -DnsServer 10.10.10.10 -DnsDomain "lab.local"
Add-DhcpServerInDC -DnsName "dc01.lab.local" -IPAddress 10.10.10.10
Restart-Service dhcpserver
```

---

## Session 6 — Prep Ubuntu Server for domain join

On SRV01 (Ubuntu Server):

```bash
sudo hostnamectl set-hostname srv01.lab.local
sudo apt update && sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit chrony
```

Point DNS at the DC. Edit `/etc/netplan/*.yaml`:
```yaml
network:
  ethernets:
    enp0s8:      # the labnet interface
      addresses: [10.10.10.20/24]
      nameservers:
        addresses: [10.10.10.10]
      routes: []
```
```bash
sudo netplan apply
```

Sync time (Kerberos is picky about clock skew):
```bash
sudo systemctl enable --now chrony
chronyc tracking
```

Confirm the DC is discoverable:
```bash
sudo realm discover lab.local
```

---

## Session 7 — Join Ubuntu Server to the domain

```bash
sudo realm join --user=Administrator lab.local
```

Enable home directory creation and allow domain login:
```bash
sudo pam-auth-update --enable mkhomedir
sudo realm permit -g "Domain Users"   # or: sudo realm permit alice
```

Verify:
```bash
id alice@lab.local
getent passwd alice@lab.local
```

SSH in as `alice@lab.local` from your host or CLI01 to confirm login + home dir creation works.

---

## Session 8 — Join Ubuntu Client (Desktop) and test interactive login

Same steps as Session 6/7, then additionally:
```bash
sudo apt install -y gnome-shell   # if not already a desktop install
```
Log out, and at the GDM login screen choose "Not listed?" and log in as `alice@lab.local`. This confirms domain auth works through the full desktop stack, not just SSH.

---

## Session 9 — Validation checklist

- [ ] `nslookup lab.local` from both Ubuntu boxes resolves to `10.10.10.10`
- [ ] `kinit alice@LAB.LOCAL` succeeds and `klist` shows a valid ticket
- [ ] `id alice@lab.local` shows correct UID/GID mapping
- [ ] SSH login as domain user creates home directory automatically
- [ ] GUI login on CLI01 as domain user works
- [ ] Changing `alice`'s password in AD (on DC01) is reflected on next Ubuntu login
- [ ] Disabling `alice` in AD blocks login on both Ubuntu boxes

---

## Session 10 (optional/stretch) — Extra services

- Samba file share on SRV01, joined to domain, accessed with domain credentials
- Group Policy: push a simple GPO (e.g., login banner) — note GPOs don't apply to Linux directly; use this to demo Windows client if you add one later
- RSAT tools on a Windows admin machine to manage the domain remotely

---

## Documenting each session as a GitHub Issue

Use one Issue per session (Session 1, Session 2, ...). Suggested labels: `session`, `windows`, `ubuntu`, `networking`, `troubleshooting`.

Each issue body:
```markdown
## Objective
What this session set out to do.

## Steps performed
- Command / action 1
- Command / action 2

## Output / evidence
(paste terminal output, attach screenshots, link video timestamp)

## Result
Success / partial / blocked — and why.

## Issues encountered
Anything that broke and how it was fixed.

## Next session
What comes next.
```

Close each issue when the session's checklist is done; reopen if you revisit it later. Videos: upload to YouTube/unlisted or store locally and link the timestamp in the issue rather than uploading raw video to the repo (keeps the repo small).

---

## Common troubleshooting

| Symptom | Likely cause |
|---|---|
| `realm discover` finds nothing | DNS on Ubuntu box isn't pointing at `10.10.10.10`, or `labnet` adapter not attached |
| `kinit` fails with clock skew error | `chrony`/NTP not synced between DC and Ubuntu |
| Domain user can log in via SSH but has no home dir | `pam-auth-update --enable mkhomedir` not run |
| `realm join` asks for password repeatedly | Wrong DN format — use `Administrator` not `Administrator@lab.local` for the join user |
| DC01 can't resolve its own domain | DNS role didn't install cleanly — rerun `Install-ADDSForest` or check `Get-DnsServerZone` |
