# suhlig.foundation.admin_user

Provisions an interactive admin OS account: zsh install, user account with a locked password, passwordless sudo through a validated `/etc/sudoers.d/<user>` file, and SSH keys from explicit entries and/or a GitHub keys URL.

The role expects to run as root (`become: true`) and must run after any role that creates extra groups the account should join, such as `geerlingguy.docker` for `docker`.

## Role variables

| Variable | Default | Description |
|---|---|---|
| `admin_user_name` | required | Login name of the account |
| `admin_user_comment` | `{{ admin_user_name }}` | GECOS comment |
| `admin_user_shell` | `/usr/bin/zsh` | Login shell |
| `admin_user_groups` | `[sudo]` | Supplementary groups, appended to the user's existing groups |
| `admin_user_authorized_keys` | `[]` | Explicit SSH public keys authorized for the account |
| `admin_user_github_user` | `""` | GitHub user whose public keys (`https://github.com/<user>.keys`) are authorized when non-empty |

## Example

```yaml
- hosts: opus
  become: true
  roles:
    - role: suhlig.foundation.admin_user
      vars:
        admin_user_name: fpuhlig
        admin_user_comment: Felix Paul Uhlig
        admin_user_github_user: fpuhlig
        admin_user_groups: [sudo, docker]
```

The account's password is locked on purpose; the user may set one later. Passwordless sudo is written to `/etc/sudoers.d/<name>` with mode `0440`, validated with `visudo -cf` before it is installed.
