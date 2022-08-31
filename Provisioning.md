Provisioning is the process of configuring a server with the software required to run Open Food Network.

The `provision.yml` playbook installs packages such as curl and git, then installs:

* [Nginx](http://nginx.org/)
* [rbenv](https://github.com/sstephenson/rbenv)
* [Ruby](https://www.ruby-lang.org/en/)
* [Postgresql](https://www.postgresql.org/)
* [Redis](https://redis.io/)
* [Unicorn](http://unicorn.bogomips.org/)

:warning: **For all ofn-install tasks make sure you update your local repos ofn-install and ofn-secrets.**

## First time: run the site.yml playbook

If the server you are provisioning has not been set up or provisioned before, you can run the `site.yml` playbook. This will run through the three main playbooks for: `setup`, `provision`, and `deploy`. The `setup` playbook includes adding the correct user accounts to the server.

```sh
ansible-playbook site.yml --limit=au-staging
```

This step can take a long time. And you might need to tweak your SSH configuration to [prevent timeouts](http://unix.stackexchange.com/questions/3026/what-do-the-options-serveraliveinterval-and-clientaliveinterval-in-sshd-conf).

## Running Ansible playbooks

Add `-vvvv` for greater debug output.

### Provisioning

To provision you just need to run the following command:
```
ansible-playbook playbooks/provision.yml --limit=<host> -e "@../ofn-secrets/<host>-prod/secrets.yml" --ask-vault-pass
```

Note provisioning requires accessing the host's secrets file therefore they should be up to date as mentioned above.

#### Using `ofn-secrets`

If you have access to the `ofn-secrets` Github repository, you can automatically fetch updated secrets and then provision with the following command:

```sh
export FETCH_OFN_SECRETS="TRUE"
ansible-playbook playbooks/provision.yml --limit=<host>
```

#### Server groups

To provision all globally managed servers, you can use the `all-prod` group:

```sh
export FETCH_OFN_SECRETS="TRUE"
ansible-playbook playbooks/provision.yml --limit=all-prod
```


Next: [[Administration of your application server|Administration]]
