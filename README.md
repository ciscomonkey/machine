# Machine Setup

Machine setup, powered by Ansible.  Finally got this simplified and cleaned up.

## Usage:

```console
$ curl -sSk https://raw.githubusercontent.com/ciscomonkey/machine/master/web_install | bash
```

### Alternative:
```console
$ mkdir ~/dev
$ git clone https://github.com/ciscomonkey/machine.git ~/dev/machine
$ cd ~/dev/machine
```

If you need to edit anything, this is the time to do it.  Once done, run:

```console
$ ./setup
```

## Github PAT

If you need a PAT to access your dotfiles repo, generate a PAT with access to the repo.  Only permissions that should be set are content:read, metadata:read.

```console
read -rs GITHUB_PAT   # paste the token, then press Enter
ansible-playbook playbook.yml -e "github_token=$GITHUB_PAT"
unset GITHUB_PAT
```

## Updating brew packages

From time to time it's always good to update the list to keep up to date.  To show missing applications and casks that are installed, but not included in the current ```roles/setup/vars/main.yml``` run:

```console
$ ansible-playbook playbook.yml --tags brew_report
```

## Todo:

* uv plugins (ruff, etc)
* App Config files:
  * ST3
  * iTerm2
  * Git
  * Hazel
* Create ~/bin
  * Populate apps - They're in github right? ;D
