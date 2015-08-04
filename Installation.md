To use the **ofn_deployment** project, you need to install:

## Ansible

Install Ansible by following the documentation on [the official Ansible site.]  If you are not already familiar with Ansible, check out the documentation on the site and keep it handy.

[the official Ansible site.]: http://docs.ansible.com/intro_installation.html

## Additional Ansible modules

You will need to install the following additional Ansible modules before running the OFN provisioning playbooks: `zzet.rbenv` and `mortik.nginx-rails`.  Install by running:

`ansible-galaxy install zzet.rbenv,1.3.0`

`ansible-galaxy install mortik.nginx-rails,v0.3`
