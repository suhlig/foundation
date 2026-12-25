# suhlig.foundation.main

Ansible role to configure things I want everywhere as a foundation.

Expects that the non-root user already exists and is used for the ssh connection.

become: true is used only where needed.

Set `main_dotfiles: false` to skip the `suhlig/dotfiles` checkout, stow bootstrap, and tmux plugins and leave the account a plain zsh login.
