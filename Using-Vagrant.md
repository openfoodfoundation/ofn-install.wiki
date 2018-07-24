Vagrant can be used for testing the provisioning and deployment processes locally. You will need a recent version of [Vagrant](https://www.vagrantup.com/docs/installation/). Vagrant also requires a VM provider, and ours is set up to work with [Virtualbox](https://www.virtualbox.org/wiki/Downloads). This process has been tested with Vagrant 2.02 and Virtualbox 5.2.10.

## Building the Vagrant server

Create and boot a virtual machine:
```sh
vagrant up
```

Run the deployment:
```sh
ansible-playbook site.yml -i inventory/dev --limit=vagrant
```

If everything was successful, you can visit your site at [[http://localhost:8080/]]. Be aware that the installation of a TLS certificate via **certbot is skipped** here. You can't test that locally. You need a live server for testing those.

[[Continue with the Administration of your application server.|Administration]]