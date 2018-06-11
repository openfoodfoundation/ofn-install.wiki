Vagrant can be used for testing the provisioning and deployment processes locally. You will need a recent version of [Vagrant](https://www.vagrantup.com/docs/installation/). Vagrant also requires a VM provider, and ours is set up to work with [Virtualbox](https://www.virtualbox.org/wiki/Downloads). ~~This process has been tested with Vagrant 1.8.4.~~ (A lot has changed since the last successful tests.)

## Building the Vagrant server

Create and boot a virtual machine:
```sh
vagrant up
```

Run the deployment:
```sh
ansible-playbook site.yml -i inventory/dev -u vagrant
```

**You probably can't run all tasks without re-configuring ssh access to the virtual machine.**

If everything was successful, you can visit your site at [[http://localhost:8080/]].

[[Continue with the Administration of your application server.|Administration]]