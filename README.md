# OCP IPI on Single KVM Host

This playbook deploys a 3-node compact OpenShift cluster on this local server.

## Prerequisites

1.  **Host OS:** A RHEL 8/9, CentOS Stream 9, or similar system with valid subscriptions.
2.  **Ansible:** `ansible-core` must be installed: `dnf install ansible-core`
3.  **Pull Secret:** You **MUST** download your pull secret from [cloud.redhat.com](https://cloud.redhat.com/openshift/install) and save it as `roles/05-openshift-install/files/pull-secret.txt`.

## How to Run

1.  Review and customize `group_vars/all.yml` for your environment (especially `base_domain`).
2.  Run the playbook from this directory:

    ```bash
    ansible-playbook -i inventory.yml playbook.yml
    ```
