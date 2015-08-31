Vagrant can be used for testing the provisioning and deployment processes locally.

## Setup

If you don't already have an Ubuntu Precise 64 box set up, run:

`vagrant box add precise64 https://cloud-images.ubuntu.com/vagrant/precise/current/precise-server-cloudimg-amd64-vagrant-disk1.box`


## Building the Vagrant server

Run:

`vagrant up`

If you need to rerun the provisioning process multiple times, the Vagrant box will be running, so use `vagrant provision` instead of `vagrant up`.


## Configuration

