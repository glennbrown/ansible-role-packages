# ansible-role-packages

An Ansible role for installing packages on Linux systems. Supports `apt`,
`dnf`, `zypper`, and `pacman` package managers with a consistent, idempotent
interface across distributions.

## Requirements

- Ansible >= 2.14
- `community.general` collection (for zypper, pacman and snap tasks)

## Role Variables

All package lists default to empty lists and are safe to omit.

### Install mode

`packages_mode` selects which lists are installed.

| Value | Installs |
|---|---|
| `package_additions` (default) | `package_list`, `package_list_group` and `package_list_host` |
| `baseline` | Only `<mgr>_base_packages` |

Any other value fails the play.

### Package manager base packages

Distro-specific baseline packages, installed only in `baseline` mode. Only the
list matching the current host's package manager is used.

| Variable | Package manager |
|---|---|
| `apt_base_packages` | Debian / Ubuntu |
| `dnf_base_packages` | Fedora / RHEL / CentOS |
| `zypper_base_packages` | openSUSE / SLES |
| `pacman_base_packages` | Arch Linux |

### Shared package lists

Installed in `package_additions` mode, regardless of package manager.

| Variable | Scope | Typical source |
|---|---|---|
| `package_list` | All hosts | `group_vars/all` |
| `package_list_group` | Host group | `group_vars/<group>` |
| `package_list_host` | Single host | `host_vars/<host>` |

The three lists are merged and deduplicated before installation, in this order:

```
package_list + package_list_group + package_list_host
```

### Snap packages

Snaps listed in `snap_packages` are installed on Debian and Ubuntu hosts, in
either `packages_mode`. The variable is ignored on other distributions. The role
installs `snapd` first if it is missing.

| Key | Required | Description |
|---|---|---|
| `name` | Yes | Name of the snap |
| `classic` | No | Install with classic confinement (default `false`) |
| `alias` | No | Alias, or list of aliases, to create |
| `app` | No | App inside the snap that the alias points to, when it differs from the snap name |

```yaml
snap_packages:
  - name: chezmoi
    classic: true
  - name: container-top
    app: ctop
    alias: ctop
```

Each snap is also linked from `/snap/bin` into `/usr/bin`. When a snap has an
`alias`, the alias is linked instead of the snap name. With the example above the
role creates `/usr/bin/chezmoi` and `/usr/bin/ctop`. The task fails rather than
overwrite a regular file that already exists in `/usr/bin`.

## Supported Platforms

| Distribution | Package manager |
|---|---|
| Debian / Ubuntu | apt |
| Fedora | dnf |
| RHEL / CentOS 8+ | dnf |
| openSUSE / SLES | zypper |
| Arch Linux | pacman |

## Example Playbook

```yaml
- hosts: all
  roles:
    - role: glennbrown.packages
      vars:
        package_list:
          - git
          - curl
          - vim

        apt_base_packages:
          - apt-transport-https
          - ca-certificates

        dnf_base_packages:
          - epel-release

        package_list_group:
          - htop

        package_list_host:
          - strace
```

### Installing the baseline

```yaml
- hosts: all
  roles:
    - role: glennbrown.packages
      vars:
        packages_mode: baseline
```

Or select it for a single run with `ansible-playbook <playbook> -e packages_mode=baseline`.

### Using group_vars / host_vars

```yaml
# group_vars/webservers.yml
package_list_group:
  - nginx
  - certbot

# host_vars/db01.yml
package_list_host:
  - postgresql-client
```

## Dependencies

No role dependencies. The `community.general` collection must be installed
when targeting zypper or pacman hosts, or installing snaps:

```bash
ansible-galaxy collection install community.general
```

## License

MIT

## Author

Glenn Brown

---

*Inspired by [GROG/ansible-role-package](https://github.com/GROG/ansible-role-package).*
