# Contributing

Thanks for your interest in improving **ansible_k8s**!

## Reporting issues

Please open a GitHub issue and include:

- Ansible version (`ansible --version`) and target OS version
- Kubernetes versions involved (from → to)
- The failing task and its output (run with `-vvv` if possible)
- Your inventory layout (hostnames/IPs may be redacted)

## Pull requests

1. Fork the repository and create a feature branch from `main`.
2. Keep changes focused; one logical change per PR.
3. Make sure the lint workflow passes locally:

   ```bash
   pip install ansible-core yamllint
   yamllint .
   (cd k8s-install && ansible-playbook --syntax-check playbooks/k8s-install-1.31.yml)
   (cd k8s-upgrade && ansible-playbook --syntax-check playbooks/upgrade-ha-k8s.yml)
   ```

4. Test playbook changes against disposable VMs (e.g. Multipass, Vagrant or
   cloud instances) and describe what you tested in the PR.
5. Update the relevant `README.md` when behaviour or variables change.

## Style

- YAML: 2-space indentation, no trailing whitespace (see `.editorconfig`).
- Give every task a descriptive `name:`.
- Keep tasks idempotent so playbooks are safe to re-run.
- Never commit real inventories, private keys or vault passwords.

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE).
