# Governed provisioning with Terraform and Ansible

Sample flows for the EE tasks `io.kestra.plugin.ee.terraform.Deploy` and `io.kestra.plugin.ee.ansible.Configure`.
Both preview the change, wait for a review, apply it and record the result as assets. Everything runs on local Docker
containers, so no cloud account is needed.

| Flow | What it does |
|---|---|
| `terraform_docker_container` | Reference for `Deploy`: one nginx container, most properties set and commented |
| `ansible_demo_hosts` | Terraform creates two SSH-ready containers and adds the day 2 actions to their deployment |
| `ansible_configure` | Reference for `Configure`: configures those two containers, one canary host first |

### Requirements

- Kestra EE 2.2 with the `plugin-ee-terraform` and `plugin-ee-ansible` plugins
- An Infrastructure tenant
- A Docker task runner that can mount the Docker socket (`volume-enabled: true`). This gives the tasks full control of
  the Docker host, so use it on a test instance only.
- A group named `Platform Ops`, or your own in `assignment.groups`

### Secrets

`ansible_demo_hosts` and `ansible_configure` need an SSH key pair, made for this demo only:

```bash
ssh-keygen -t ed25519 -N '' -C ansible-demo -f ansible_demo_key
```

Add two secrets to the namespace, and don't commit the files:

| Secret | Value |
|---|---|
| `ANSIBLE_DEMO_SSH_KEY` | content of `ansible_demo_key`, including the last line break |
| `ANSIBLE_SSH_PUB_KEY` | content of `ansible_demo_key.pub`, on one line without a line break at the end |

### Try it

1. Run `ansible_demo_hosts` with `apply` and approve the plan.
2. Open the `ansible-demo` deployment in the assets. It has two actions, Infrastructure and Configuration.
3. Run Configuration with `apply` and a release. The review shows the diff of each file on each host.
4. Change a file outside Kestra: `docker exec ansible-demo-web1 sh -c 'echo hacked > /etc/motd'`
5. Run Configuration with `drift_check`, then revert or keep the drift.
6. Clean up: run Infrastructure with `destroy`.

### Good to know

- Both actions share the lock of the deployment. A drift check that finds it held is cancelled with a warning, so space
  out scheduled checks.
- Replacing a container, for example by changing the SSH key, loses its configuration. Run Configuration again.
- `ANSIBLE_HOST_KEY_CHECKING` is off because the hosts are throwaway. Remove it for real hosts.
