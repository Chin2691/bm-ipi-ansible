# OCP IPI on Single KVM Host (Ansible 2.17+ Compatible)

This playbook deploys a 3-node compact OpenShift cluster on this local server.

It is updated to use Fully Qualified Collection Names (FQCN) and includes an `ansible.cfg` and `collections/requirements.yml` for compatibility with modern Ansible.

## Prerequisites

1.  **Host OS:** A RHEL 8/9, CentOS Stream 9, or similar system with valid subscriptions.
2.  **Ansible:** `ansible-core` (e.g., 2.17+) and `ansible-galaxy` must be installed.
3.  **Pull Secret:** You **MUST** download your pull secret from [cloud.redhat.com](https://cloud.redhat.com/openshift/install) and save it as `roles/05-openshift-install/files/pull-secret.txt`.

## How to Run

1.  Review and customize `group_vars/all.yml` for your environment (especially `base_domain`).
2.  Run the playbook from this directory. The `ansible.cfg` and `pre_tasks` will handle the rest.

    ```bash
    # The playbook will automatically install needed collections
    ansible-playbook playbook.yml
    ```
