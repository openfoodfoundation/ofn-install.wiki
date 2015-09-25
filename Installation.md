## Install Ansible

You need Ansible on your computer to run the playbooks. You don't need to install Ansible on your server.

Follow the [official Ansible installation] documentation. It describes the best way to install Ansible on your operating system. There are packages for apt, yum, portage and more.

Once you have Ansible, run the following commands to install the dependencies of the playbooks.

```sh
ansible-galaxy install zzet.rbenv,1.3.0
ansible-galaxy install mortik.nginx-rails,v0.3
```

[[Continue with the Setup of the playbooks.|Setup]]

[official Ansible installation]: http://docs.ansible.com/intro_installation.html