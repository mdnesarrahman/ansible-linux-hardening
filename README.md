# Ansible Linux Hardening
One playbook that applies basic SSH, file and kernel settings to lab servers.

## How to run
1. Put your own lab server's address in `inventory.ini`.
2. See what would change: `ansible-playbook -i inventory.ini harden.yml --check --diff`
3. Apply: `ansible-playbook -i inventory.ini harden.yml`

Keep one SSH session open while testing. Needs a system whose sshd reads `sshd_config.d`.

## Testing status
Only the syntax check has been run. Not yet tested on a real server: try it in a lab with --check first.
