# ATCE | Cross-Platform Infrastructure Automation

**CS320 Final Project · Bay Mills Community College · December 2026**  
**Author:** Kristine Johnson

## Overview

This project uses Ansible to automate the deployment, configuration, security, and validation of Windows and Linux infrastructure in a simulated environment for the Alliance for Tribal Clean Energy (ATCE).

For an Indigenous-led nonprofit, repeatable infrastructure management can reduce administrative overhead, support service continuity, and help protect organizational information. The project demonstrates how infrastructure as code can support those objectives through consistent configuration, reusable automation, and documented verification.

## Architecture

| Component            | Lab configuration                        |
| -------------------- | ---------------------------------------- |
| Hypervisor           | Proxmox VE                               |
| Control node         | Ubuntu 24.04 on WSL2, Visual Studio Code |
| Automation engine    | Ansible Core 2.16.3, Python 3.12         |
| Windows managed host | `atce-win01`, Windows 11 Education       |
| Linux managed host   | `atce-linux01`, AlmaLinux 10.2           |
| Windows management   | WinRM with NTLM authentication           |
| Linux management     | SSH with sudo privilege escalation       |
| Source control       | Git and GitHub                           |
| Web hostname         | `atce.lab.test`                          |
| Local mail hostname  | `mail.atce.lab.test`                     |

```mermaid
flowchart TD
    A[Ansible controller - WSL2] --> B[site.yml]
    B --> C[windows.yml]
    B --> D[linux.yml]
    C --> E[Windows 11 Education - WinRM]
    D --> F[AlmaLinux 10.2 - SSH]
    E --> G[Software / Security / BitLocker / Updates / Monitoring]
    F --> H[NGINX / firewalld / Postfix / FreeRADIUS]
```

## Repository structure

```text
.
├── ansible.cfg
├── inventories/
│   ├── hosts.yml
│   └── group_vars/
│       ├── linux.yml
│       └── windows.yml
├── playbooks/
│   ├── site.yml
│   ├── windows.yml
│   ├── linux.yml
│   └── individual service playbooks
├── roles/
│   ├── windows_software/
│   ├── windows_security/
│   ├── windows_bitlocker/
│   ├── windows_monitoring/
│   ├── windows_updates/
│   ├── nginx/
│   ├── linux_firewall/
│   ├── email_server/
│   └── freeradius/
├── requirements.yml
├── .gitignore
└── README.md
```

Roles contain `tasks/main.yml` and supporting defaults, handlers, templates, and files where appropriate. The individual playbooks coordinate roles; the platform and site playbooks import those individual playbooks. Local-only resources include the encrypted `vars/radius_vault.yml`, installer binaries, and private validation evidence.

## System requirements and preparation

- A Linux Ansible controller with Python, Git, SSH, and WinRM Python dependencies.
- Windows 11 with administrative access, working WinRM, internet access for installers and updates, and TPM/UEFI support for the configured BitLocker baseline.
- AlmaLinux 10.x with Python 3, SSH, sudo, working package repositories, and SELinux enabled.
- Network connectivity between the controller and both managed hosts; approved management firewall rules and adequate disk space.
- VM snapshots and independently accessible BitLocker recovery information before deployment or reboot testing.
- Obtain the Microsoft Office Deployment Tool from Microsoft and place the extracted `setup.exe` in `roles/windows_software/files/office/`.

Clone the repository and run commands from its root:

```bash
git clone https://github.com/kristinealli/Automation-Final-Project.git
cd Automation-Final-Project
```

Use an isolated Python environment for a new controller if desired:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible-core==2.16.3' pywinrm
ansible-galaxy collection install -r requirements.yml
```

The following collection versions were verified in the lab:

| Collection          | Version |
| ------------------- | ------- |
| `ansible.windows`   | 2.2.0   |
| `community.windows` | 2.1.0   |
| `ansible.posix`     | 1.5.4   |
| `community.general` | 8.3.0   |

These versions document the tested environment, support status and test upgraded dependencies before deploying elsewhere.

## Inventory and variables

The project uses `inventories/hosts.yml` and platform-specific group variables. Update the existing inventory with the actual addresses for your environment. The following is an illustrative inventory:

```yaml
all:
    children:
        windows:
            hosts:
                atce-win01:
                    ansible_host: 192.0.2.10
        linux:
            hosts:
                atce-linux01:
                    ansible_host: 192.0.2.20
```

Configure SSH authentication, Linux administrative username, and Windows WinRM settings in the corresponding group variables. Verify SSH host fingerprints and configure trusted WinRM HTTPS in a new environment. Restrict management access to authorized systems/ do not expose WinRM to the internet.

| Variable or setting     | Purpose                                                          |
| ----------------------- | ---------------------------------------------------------------- |
| `ATCE_WINDOWS_USER`     | Windows administrative username environment variable             |
| `ATCE_WINDOWS_PASSWORD` | Windows password environment variable                            |
| `ansible_host`          | Managed host address                                             |
| `ansible_user`          | Connection username, configured through group variables          |
| `atce_web_hostname`     | NGINX virtual host name                                          |
| `atce_web_root`         | Custom website document root                                     |
| `atce_certificate`      | Public TLS certificate path                                      |
| `atce_private_key`      | TLS private key path                                             |
| `firewall_zone`         | Target firewalld zone; `public` in the lab                       |
| `firewall_interface`    | Managed network interface; `ens18` in the lab                    |
| `web_services`          | Allowed HTTP and HTTPS services                                  |
| `management_rule`       | Source-restricted SSH rich rule; adapt to your management subnet |
| `radius_shared_secret`  | Vault-protected RADIUS client secret                             |
| `radius_test_password`  | Vault-protected RADIUS test user password                        |

Review every role's `defaults/main.yml`, where present, and the inventory group variables for additional application paths, security settings, mail configuration, authentication settings, and update options. The tested NGINX template uses fixed document-root and certificate paths; if changing those paths, update the template as well.

### Credentials

From the controller, load Windows credentials without entering literal passwords in shell history:

```bash
read -r -p 'Windows username: ' ATCE_WINDOWS_USER
read -rs -p 'Windows password: ' ATCE_WINDOWS_PASSWORD; echo
export ATCE_WINDOWS_USER ATCE_WINDOWS_PASSWORD
```

Create the local FreeRADIUS Vault file if it does not already exist:

```bash
mkdir -p vars
ansible-vault create vars/radius_vault.yml
```

Inside the Vault editor, use the following structure with unique, strong values (replace placeholders):

```yaml
radius_shared_secret: "REPLACE_WITH_UNIQUE_RANDOM_SECRET"
radius_test_password: "REPLACE_WITH_UNIQUE_RANDOM_PASSWORD"
```

After saving, restrict file permissions and confirm the file is ignored:

```bash
chmod 600 vars/radius_vault.yml
git check-ignore vars/radius_vault.yml
```

Keep the Vault password separate from the repository. Preserve the same secrets across repeat runs unless intentionally rotating them. `-K` requests the Linux sudo password; `--ask-vault-pass` requests the Vault decryption password. Neither is the RADIUS user password.

## Running the automation

Check the inventory and connectivity first:

```bash
ansible-inventory --graph
ansible windows -m ansible.windows.win_ping
ansible linux -m ansible.builtin.ping
ansible-playbook playbooks/site.yml --syntax-check --ask-vault-pass
ansible-playbook playbooks/site.yml --list-hosts --ask-vault-pass
ansible-playbook playbooks/site.yml --list-tasks --ask-vault-pass
```

Before running the full site on a new host, review all defaults, test individual roles and confirm recovery readiness. The playbooks can change security settings, install software, encrypt disks, and restart Windows.

### Individual playbooks

| Playbook (under `playbooks/`)    | Role                 | Function                                                          |
| -------------------------------- | -------------------- | ----------------------------------------------------------------- |
| `install_software_windows.yml`   | `windows_software`   | Unattended software installation and executable verification      |
| `configure_security_windows.yml` | `windows_security`   | Windows security baseline and validation                          |
| `enable_bitlocker.yml`           | `windows_bitlocker`  | Disk encryption, TPM and recovery protector verification          |
| `system_monitoring_windows.yml`  | `windows_monitoring` | CPU, memory and disk resource reporting                           |
| `windows_updates_reboot.yml`     | `windows_updates`    | Update installation, conditional reboot, post-installation checks |
| `configure_nginx.yml`            | `nginx`              | Custom HTTP/HTTPS virtual host and TLS validation                 |
| `configure_firewall_linux.yml`   | `linux_firewall`     | Persistent web rules and restricted SSH management                |
| `install_email_server.yml`       | `email_server`       | Local Postfix account and SMTP delivery validation                |
| `configure_freeradius.yml`       | `freeradius`         | Local RADIUS client, test user and authentication validation      |

```bash
ansible-playbook playbooks/install_software_windows.yml
ansible-playbook playbooks/configure_security_windows.yml
ansible-playbook playbooks/enable_bitlocker.yml
ansible-playbook playbooks/system_monitoring_windows.yml
ansible-playbook playbooks/windows_updates_reboot.yml
ansible-playbook playbooks/configure_nginx.yml -K
ansible-playbook playbooks/configure_firewall_linux.yml -K
ansible-playbook playbooks/install_email_server.yml -K
ansible-playbook playbooks/configure_freeradius.yml -K --ask-vault-pass
```

### Integrated orchestration

```bash
# Windows only
ansible-playbook playbooks/windows.yml

# Linux only
ansible-playbook playbooks/linux.yml -K --ask-vault-pass

# Entire infrastructure
ansible-playbook playbooks/site.yml -K --ask-vault-pass
```

The Windows coordinator runs software, security, BitLocker, updates, and monitoring in that order. Linux runs NGINX, firewall, Postfix, and FreeRADIUS. Each imported playbook retains its own host targeting and privilege settings.

### Logging and repeatability

```bash
mkdir -p evidence
set -o pipefail
ansible-playbook playbooks/site.yml -K --ask-vault-pass 2>&1 | tee evidence/site_role_initial.log
ansible-playbook playbooks/site.yml -K --ask-vault-pass 2>&1 | tee evidence/site_role_idempotence.log
```

Repeat runs should converge on the desired configuration. New Windows updates, intentional configuration changes, or remediation can legitimately produce changed tasks. Keep raw evidence private and inspect it before sharing.

## Security design

| Service                    | Port     | Lab access policy                               |
| -------------------------- | -------- | ----------------------------------------------- |
| HTTP                       | TCP 80   | Allowed by Linux firewall                       |
| HTTPS                      | TCP 443  | Allowed by Linux firewall                       |
| SSH                        | TCP 22   | Restricted to authorized IPv4 management subnet |
| SMTP                       | TCP 25   | IPv4 loopback only                              |
| RADIUS authentication      | UDP 1812 | Local client test; no inbound firewall opening  |
| RADIUS accounting          | UDP 1813 | No inbound firewall opening                     |
| Cockpit                    | TCP 9090 | Not allowed by the public-zone firewall         |
| MariaDB (existing service) | TCP 3306 | Loopback listener observed                      |

The Linux firewall retains a default DROP target. SELinux remains enforcing. Existing SSH TCP forwarding restrictions are preserved. NGINX uses a separate name-based virtual host so the prior WordPress site can remain intact. Postfix disables external delivery and uses a local account with a noninteractive shell. FreeRADIUS credentials are supplied through Ansible Vault, with sensitive tasks protected using `no_log` and sanitized reporting.

Windows credentials are supplied through environment variables. BitLocker uses XTS-AES 256 with TPM and recovery protectors. Recovery passwords, private keys, Vault passwords, installer binaries, and raw logs should not be published. Environment variables and `no_log` reduce exposure but do not protect against all privileged local access or debugging tools.

Before publication, inspect staged files and repository history for secrets.

```bash
unset ATCE_WINDOWS_USER ATCE_WINDOWS_PASSWORD
```

## Validation results

On December 9, 2026, the full site playbook was executed twice against the configured lab infrastructure. Both executions returned identical recap counts:

| Host         |      OK | Changed | Unreachable | Failed | Skipped | Rescued | Ignored |
| ------------ | ------: | ------: | ----------: | -----: | ------: | ------: | ------: |
| atce-win01   |      55 |       0 |           0 |      0 |      15 |       0 |       0 |
| atce-linux01 |      77 |       0 |           0 |      0 |       2 |       0 |       0 |
| **Total**    | **132** |   **0** |       **0** |  **0** |  **17** |   **0** |   **0** |

These results demonstrate repeatability and successful validation of the existing baseline.

Additional validation included:

- Windows: software executable checks, security assertions, BitLocker at 100% XTS-AES 256 with active protection, resource reporting, and no remaining updates or reboot required within the tested update scope.
- NGINX: HTTP and HTTPS returned `200 OK`; custom page content was verified through Ansible and displayed from the Windows browser. HTTPS was independently validated with curl using the lab certificate.
- Firewall: runtime and permanent rules checked, management connectivity retained, and rules verified after reboot.
- Postfix: service active and enabled; independent SMTP submission and matching queue ID in the local mailbox demonstrated actual mail delivery.
- FreeRADIUS: configuration check returned exit code zero, service active and enabled, and automated authentication returned `Access-Accept`, including after reboot and integrated deployment.

### Independent verification

On AlmaLinux:

```bash
systemctl is-active nginx firewalld postfix radiusd
systemctl is-enabled nginx firewalld postfix radiusd
sudo nginx -t
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --list-all
sudo ss -tulnp
sudo postfix check
sudo tail -n 35 /var/spool/mail/atcemail
sudo postqueue -p
sudo radiusd -C; echo $?
getenforce
```

For browser testing, add a local hosts-file mapping for `atce.lab.test` to the actual Linux IP address on the Windows test machine. Visit `http://atce.lab.test` and `https://atce.lab.test`. The self-signed certificate is not automatically trusted by the browser. For certificate-validated command-line testing, securely copy and verify the public certificate, then use:

```bash
read -r -p 'Linux server IP: ' LINUX_IP
curl -I --resolve "atce.lab.test:80:$LINUX_IP" http://atce.lab.test/
curl -I --cacert /tmp/atce.crt --resolve "atce.lab.test:443:$LINUX_IP" https://atce.lab.test/
```

On Windows, run in administrative PowerShell:

```powershell
Get-BitLockerVolume -MountPoint 'C:' | Select-Object VolumeStatus, ProtectionStatus, EncryptionMethod, EncryptionPercentage
```

## Troubleshooting

| Symptom                                              | Diagnosis and corrective action                                                                                                                                                                                                                                       |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WinRM reports NTLM requires a username               | Windows environment variables were missing in a new WSL session. Reload credentials and repeat `win_ping`.                                                                                                                                                            |
| Windows recovery or update startup issue             | Check recovery readiness and boot configuration before rebooting. DISM, SFC, CHKDSK, update presence, and pending-reboot checks were used during recovery validation. Do not decrypt or alter TPM state merely to repeat a role.                                      |
| NGINX shows the previous WordPress site              | Use the intended hostname rather than the bare IP address; verify the virtual host using `nginx -t` and curl `--resolve`.                                                                                                                                             |
| Browser certificate warning                          | Expected for the self-signed lab certificate. Verify the certificate explicitly; use trusted PKI in production.                                                                                                                                                       |
| curl error 77                                        | The local certificate file was unavailable. Restore a verified public certificate at the specified path.                                                                                                                                                              |
| firewalld Python package appears unavailable         | The Python firewall module was already installed and importable in the lab. Check `python3 -c 'import firewall'` and the package owning the module before adding dependencies.                                                                                        |
| Postfix cannot create `/var/lib/postfix/master.lock` | SELinux audit records confirmed an incorrect `var_lib_t` label. Restoring the expected `postfix_data_t` context resolved startup without disabling SELinux. Inspect `ls -ldZ`, `matchpathcon`, and audit logs; use `restorecon` for confirmed label drift.            |
| FreeRADIUS configuration validation fails            | The packaged EAP configuration referenced a missing `server.pem`. Initialize the required lab certificates with the packaged bootstrap mechanism, verify permissions and SELinux contexts, and repeat `radiusd -C`. The role incorporates certificate initialization. |
| SSH tunnel to Cockpit rejected                       | Existing `AllowTcpForwarding no` policy intentionally blocks the tunnel. Preserve the security control rather than opening an unnecessary management port.                                                                                                            |

Use `journalctl -u nginx`, `journalctl -u postfix`, or `journalctl -u radiusd` to investigate service failures.

## Known limitations and future improvements

- The project was validated on an existing, isolated Proxmox lab; fresh-host deployment and other operating system versions require additional testing.
- HTTPS uses a self-signed certificate. Automated renewal and production certificate lifecycle management are not implemented as demonstrated here.
- Postfix provides local SMTP delivery only; external delivery, IMAP/POP3, and webmail are outside scope.
- FreeRADIUS demonstrates local authentication rather than production enterprise 802.1X or federated identity. Independent negative authentication testing was not completed; accounting functionality was not independently tested.
- Monitoring is a point-in-time report, not a continuous observability platform.
- Windows update availability depends on configured update sources and timing. Software installation depends on vendor availability and licensing.
- The tested security baseline is not a comprehensive compliance certification. Production deployment would require threat modeling, approved identity management, backup and recovery procedures, security monitoring, and organization-specific governance.
- Future development could add CI syntax/lint checks, disposable-VM integration tests, certificate renewal, centralized monitoring, and more configurable role parameters.

## Development and source control

The project was developed incrementally: inventory and connectivity, individual Windows and Linux automation, troubleshooting and validation, role refactoring, and integrated orchestration. Git history records these milestones. Each role was tested individually before the full site was executed twice.

## License

Refer to the repository's `LICENSE` file. Third-party software, installers, and dependencies remain subject to their respective licenses. The ATCE name is used as an educational test-case only and were not contacted, consulted, or affiliated with this course project.
