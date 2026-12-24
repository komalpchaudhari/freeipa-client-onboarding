# FreeIPA Client Onboarding Ansible Workflow

Production-ready Ansible workflow to onboard **Ubuntu 22.04**, **Ubuntu 24.04**, **Oracle Linux 8**, and **Oracle Linux 9** client machines to a **FreeIPA** master using the latest `freeipa.ansible_freeipa` collection (`>=1.18.0`).

## Workflow Steps

1. **Validate OS and existing domain integration** (`01_validate_os_and_domain.yml`): Verifies OS support and detects whether the host is already joined to Active Directory or FreeIPA using `realm list`, `/etc/ipa/default.conf`, and `/etc/sssd/sssd.conf`.
2. **Leave Active Directory if joined** (`02_leave_ad.yml`): Executes `realm leave` (with optional vaulted credentials), backs up and removes stale SSSD/krb5 configuration, and verifies the host has left AD.
3. **Install OS packages and join FreeIPA with random OTP** (`03_install_packages.yml`, `04_register_host_and_join_ipa.yml`): Installs Ubuntu/Oracle Linux client packages, pre-registers the host on the FreeIPA master via `freeipa.ansible_freeipa.ipahost` (`random: true`, `update_password: on_create`), captures the generated OTP, and joins using `freeipa.ansible_freeipa.ipaclient`.
4. **Add normal AD user(s) to external group** (`05_manage_external_group.yml`): Ensures the external group exists, adds trusted AD users via `externalmember`, and optionally maps the external group into a POSIX wrapper group (required by FreeIPA for HBAC/sudo rules).
5. **Create HBAC rule** (`06_manage_hbac.yml`): Creates the host-specific HBAC rule attaching the default Linux Administrators group, the matching tier group (`server_tier`: `zero` or `one`), and the host's AD user group, along with deduplicated HBAC services.
6. **Create sudo rules** (`07_manage_sudo.yml`):
   - Default Linux Administrators group (`sudo_<host>_linux_admins`).
   - Matching tier group (`sudo_<host>_tier_<tier>`).
   - Per-user rules (`sudo_<host>_<user>`) for any `ad_users` entry with `sudo_enabled: true`, registering unique `ipasudocmd` entries and per-user external/POSIX wrapper groups.
7. **Configure `default trust view` ID override** (`08_manage_idoverride.yml`): Adds each AD user to `default trust view` with `homedir: /home/%u`, `shell: /bin/bash`, and optional `sshpubkey` if provided in `host_vars`.

## Directory Structure

```text
freeipa-client-onboarding/
├── ansible.cfg
├── collections/
│   └── requirements.yml
├── inventory/
│   └── production/
│       ├── hosts.yml
│       ├── group_vars/
│       │   ├── all/
│       │   │   ├── config.yml
│       │   │   ├── identity.yml
│       │   │   └── users.yml
│       │   ├── ipa_masters.yml
│       │   └── ipa_clients.yml
│       └── host_vars/
│           ├── ubuntu22-client01.example.com.yml
│           ├── ubuntu24-client01.example.com.yml
│           ├── ol8-client01.example.com.yml
│           └── ol9-client01.example.com.yml
├── playbooks/
│   ├── site.yml
│   ├── manage_linux_admins.yml
│   └── cleanup.yml
├── roles/
│   └── freeipa_client_onboarding/
│       ├── defaults/main.yml     # Non-changeable / static baseline defaults
│       ├── vars/
│       │   ├── Debian.yml        # Ubuntu 22/24 packages
│       │   └── RedHat.yml        # Oracle Linux 8/9 packages
│       ├── handlers/main.yml
│       └── tasks/
│           ├── main.yml
│           ├── 01_validate_os_and_domain.yml
│           ├── 02_leave_ad.yml
│           ├── 03_install_packages.yml
│           ├── 04_register_host_and_join_ipa.yml
│           ├── 05_manage_external_group.yml
│           ├── 06_manage_hbac.yml
│           ├── 07_manage_sudo.yml
│   │       └── 08_manage_idoverride.yml
│   ├── freeipa_client_cleanup/
│   │   ├── defaults/main.yml
│   │   └── tasks/
│   │       ├── main.yml
│   │       ├── 01_remove_sudo_rules.yml
│   │       ├── 02_remove_hbac_rule.yml
│   │       ├── 03_uninstall_ipa_client.yml
│   │       └── 04_remove_host_from_ipa.yml
│   └── freeipa_linux_admins/
│       ├── defaults/main.yml
│       └── tasks/
│           ├── main.yml
│           ├── 01_manage_admin_groups.yml
│           └── 02_manage_admin_idoverride.yml
└── vault_example.yml
```

## Variable Placement

| Location | Purpose |
| --- | --- |
| `inventory/production/host_vars/*.yml` | Mostly changeable per-host values: `ad_users`, `ssh_public_key`, `hbac_rule_name`, `hbac_services`, `sudo_rule_enabled`, `sudo_commands`, `sudo_options`, `client_ip_address` |
| `inventory/production/group_vars/*.yml` | Common environment values: `ipa_master_host`, `ipa_domain`, `ipa_realm`, `ipa_servers`, `ipa_external_group`, `ipa_posix_group`, `default_hbac_services`, client enrollment options |
| `roles/freeipa_client_onboarding/defaults/main.yml` | Non-changeable baseline values: `supported_os_matrix`, `ipa_idview_name` (`default trust view`), `ipa_idoverride_homedir` (`/home/%u`), `ipa_idoverride_shell` (`/bin/bash`) |

## Usage

1. Install required Ansible Galaxy collections:

   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ```

2. Create and encrypt your vault file from `vault_example.yml`:

   ```bash
   cp vault_example.yml vault.yml
   ansible-vault encrypt vault.yml
   ```

3. Create/update Linux administrator groups and `default trust view` ID overrides from `group_vars/all/users.yml`:

   ```bash
   ansible-playbook playbooks/manage_linux_admins.yml -e @vault.yml --ask-vault-pass
   ```

4. Run a syntax check and execute the onboarding playbook:

   ```bash
   ansible-playbook playbooks/site.yml --syntax-check
   ansible-playbook playbooks/site.yml -e @vault.yml --ask-vault-pass
   ```

4. Target a single host or reuse after joining to only update groups, HBAC, sudo, and ID overrides:

   ```bash
   # Add/update users, external group, HBAC, sudo, and ID override on an already-joined host
   ansible-playbook playbooks/site.yml -e @vault.yml --ask-vault-pass \
     --limit ubuntu22-client01.example.com --tags ipa_post

   # Or run only specific post-join steps
   ansible-playbook playbooks/site.yml -e @vault.yml --ask-vault-pass \
     --limit ubuntu22-client01.example.com --tags external_group,hbac,sudo,idoverride
   ```

5. Decommission / clean up a host from FreeIPA (preserves users in groups, groups, ID overrides, and shared sudo commands):

   ```bash
   ansible-playbook playbooks/cleanup.yml -e @vault.yml --ask-vault-pass \
     --limit ubuntu22-client01.example.com -e confirm_cleanup=true
   ```

## Prerequisites

- Passwordless/key-based SSH from the Ansible control node to both `ipa_masters` and `ipa_clients`.
- Active AD trust already established on the FreeIPA master before adding AD users to external groups or `default trust view`.
- DNS resolution working between clients and the FreeIPA master (`ipa_master_host`).
- `ansible-core >= 2.14` recommended.
