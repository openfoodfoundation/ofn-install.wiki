## Install Ansible

You need Ansible on your computer to run the playbooks. You don't need to install Ansible on your server.

You will need a recent version of Ansible. These playbooks have been tested with Ansible 2.1.

Follow the [official Ansible installation] documentation. It describes the best way to install Ansible on your operating system. There are packages for apt, yum, portage and more.

The playbooks also depend on a few community roles. You can install them locally:

```sh
ansible-galaxy install \
    geerlingguy.security \
    jdauphant.nginx \
    thefinn93.letsencrypt \
    zzet.rbenv \
    --roles-path ./community
```


Next: [[Setup of the playbooks|Setup]]

[official Ansible installation]: http://docs.ansible.com/intro_installation.html
