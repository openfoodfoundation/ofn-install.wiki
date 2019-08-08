## Install Ansible

You need Ansible on your computer to run the playbooks. You don't need to install Ansible on your server.

You will need a recent version of Ansible. These playbooks have been tested with Ansible 2.7.

Follow the [official Ansible installation](http://docs.ansible.com/ansible/intro_installation.html) documentation. It describes the best way to install Ansible on your operating system. There are packages for apt, yum, portage and more.


## Setup of the Ansible playbooks

* Fork the `ofn-install` repository.
* Clone the forked copy:

```
git clone https://github.com/<your-org>/ofn-install.git
```

Run this inside `/ofn-install` to install the community role dependencies of the playbooks.

```sh
bin/setup
```

## Setup a server instance

You will need to set up an instance of [Ubuntu "Xenial Xerus" x64 server](https://wiki.ubuntu.com/XenialXerus/ReleaseNotes) (a.k.a. *an Ubuntu 16.04 Xenial 64 box*), though this may work on other Debian based systems too. See current [[servers and domains]] to get an idea of what other teams have used.

You will need to ensure Python2.7 is installed on your server, and that /usr/bin/python points to Python2.7. 

If you are going through this process the first time, you probably want to test it on your local machine first. Jump to [[Using Vagrant]] to create a local virtual machine and run the provisioning on that. You will have a real installation of the Open Food Network app on that virtual machine and will be able to test everything first.


## Seed data

OFN is installed with Australia's states by default. The Open Food Foundation collects more [localisation data repositories] of other countries. They follow the name scheme `l10n_<country-code>` like [l10n_gb] or [l10n_fr].

If you are the first to run an OFN app for a country, you have to create a repository with that data first. It should contain a file called [states.yml].

Publish that repository somewhere accessible for your server. The Open Food Foundation will be happy to put your repository amongst the others. Then change the `l10n_repo` variable in your inventory to match your repository.

[localisation data repositories]: https://github.com/openfoodfoundation/?query=l10n_
[l10n_gb]: https://github.com/openfoodfoundation/l10n_gb
[l10n_fr]: https://github.com/openfoodfoundation/l10n_fr
[states.yml]: https://github.com/openfoodfoundation/openfoodnetwork/blob/master/db/default/spree/states.yml


## SSL certificate files

For production and staging environments, you will need SSL certificates for the domain name. ofn-install uses [Let's Encrypt](https://letsencrypt.org/) to automatically request a free certificate.



Next: [[Configuration of ofn-install|Configuration]]
