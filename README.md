Ansible playbooks for setting up personal environments.

## Playbooks

| File | Target | Description |
|---|---|---|
| `ubuntu-local.yml` | Ubuntu Desktop (laptop) | Core packages, Docker, GUI tools, dwm, ghostty, zsh, tmux, neovim, dev toolchains |
| `ubuntu-server.yml` | Ubuntu Server | Core packages, Docker, NVIDIA 580 driver from Ubuntu's signed prebuilt modules + Container Toolkit, zsh, tmux, neovim, dev toolchains, nvtop, jj |
| `ubuntu-container.yml` | Ubuntu Docker | Core packages, zsh, tmux, neovim, nodejs |
| `macos.yml` | macOS Desktop | Homebrew packages, Rex, neovim, dev toolchains |

## Usage

Run via `ansible-pull` (no clone needed) or from a local checkout.

### Remote pull

```bash
ansible-pull -U https://github.com/iamgianluca/ansible.git ubuntu-local.yml --ask-become-pass    # Ubuntu Desktop
ansible-pull -U https://github.com/iamgianluca/ansible.git ubuntu-server.yml --ask-become-pass   # Ubuntu Server
ansible-pull -U https://github.com/iamgianluca/ansible.git ubuntu-container.yml                  # Docker Container
ansible-pull -U https://github.com/iamgianluca/ansible.git macos.yml                         # macOS Desktop
```

`ubuntu-local.yml` and `ubuntu-server.yml` require root privileges (`--ask-become-pass`).

### Local checkout

```bash
make playbook-ubuntu   # run ubuntu-local.yml with --ask-become-pass
make pull              # ansible-pull ubuntu-local.yml from main (PLAYBOOK= to change)
```

## Development

Dry-run a playbook before committing:

```bash
PLAYBOOK=<playbook name> make dry-run-ubuntu
```

Test in a disposable container (requires Docker):

```bash
make build-ubuntu   # build the sandbox container
make run-ubuntu     # shell into it
make playbook-ubuntu # run ubuntu-local.yml inside the container
make restart-ubuntu # rebuild + re-enter (after changing a task)
make stop           # kill the container
```
