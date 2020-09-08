Ordered by timezone, not considering seasonal adjustments. If there are multiple zones we guess the zone with the most users.

These are the instances managed by the global team:
|Timezone| ID  | Server                              | Version |
|--------|-----|-------------------------------------|---------|
| UTC+11 | AU  | https://www.openfoodnetwork.org.au/ | v3.2.6  |
| UTC+01 | DE  | https://openfoodnetwork.de          | same as above |
| UTC+01 | BE  | https://www.openfoodnetwork.be      | same as above  |
| UTC+01 | FR  | https://openfoodfrance.org          | same as above  |
| UTC+01 | ES  | https://app.katuma.org              | same as above  |
| UTC+00 | UK  | https://openfoodnetwork.org.uk      | same as above  |
| UTC-05 | CA  | https://openfoodnetwork.ca          | same as above  |
| UTC-05 | US  | https://openfoodnetwork.net         | same as above  |

We have other instances managed by local teams, for example, NZ, ZA, RU, BR, etc. These instances may not be running the same versions.

:warning: **For all ofn-install tasks make sure you update your local repos ofn-install and ofn-secrets.**

### Provisioning

To provision you just need to run the following command:
```
ansible-playbook playbooks/provision.yml --limit=<host> -e "@../ofn-secrets/de-prod/secrets.yml" --ask-vault-pass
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

### Deployment

To deploy a particular server run

```
ansible-playbook playbooks/deploy.yml --limit=au-prod -e "git_version=v2.2.2"
```

Note deploys don't require access to secrets files.

#### Server groups

You can make is of the existing server groups to execute multiple deployments in parallel, so far only Europe. You can use it as follows:

```
ansible-playbook playbooks/deploy.yml --limit=europe -e "github_key=openfoodfoundation:v2.2.2"
```

To deploy to all globally managed servers, you can use the `all-prod` server group:

```sh
ansible-playbook playbooks/deploy.yml --limit=all-prod -e "github_key=openfoodfoundation:v2.5.0"
```