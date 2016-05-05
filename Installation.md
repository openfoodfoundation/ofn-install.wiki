## Install Ansible

You need Ansible on your computer to run the playbooks. You don't need to install Ansible on your server.

Follow the [official Ansible installation] documentation. It describes the best way to install Ansible on your operating system. There are packages for apt, yum, portage and more.

Once you have Ansible, run the following commands inside `/ofn_deployment` to install the role dependencies of the playbooks.

```sh
bin/setup
```

Next: [[Setup of the playbooks|Setup]]

[official Ansible installation]: http://docs.ansible.com/intro_installation.html
