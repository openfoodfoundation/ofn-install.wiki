Ordered by timezone, not considering seasonal adjustments. If there are multiple zones we guess the zone with the most users.

|Timezone| ID     | Server                              | Version | globally managed |
|--------|--------|-------------------------------------|---------|------------------|
| UTC+11 | AU     | http://prod2.openfoodnetwork.org.au | v1.31.0+[patch](https://github.com/openfoodfoundation/openfoodnetwork/compare/au-prod) | :heavy_check_mark: |
| UTC+01 | DE     | http://openfoodnetwork.de           | v2.2.2  | :heavy_check_mark: |
| UTC+01 | BE     | http://www.openfoodnetwork.be       | v2.2.2  | :heavy_check_mark: |
| UTC+01 | FR     | http://openfoodfrance.org           | v2.2.2 | :heavy_check_mark: |
| UTC+01 | ES     | http://app.katuma.org               | v2.2.2  | :heavy_check_mark: |
| UTC+01 | NO     | http://openfoodnetwork.no           | v1.23.0 | :stop_sign: Sigmund |
| UTC+00 | UK     | http://openfoodnetwork.org.uk       | v2.2.2  | :heavy_check_mark: |
| UTC-05 | CA     | http://openfoodnetwork.ca           | v2.2.2  | :heavy_check_mark: |
| UTC-05 | US     | http://openfoodnetwork.net          | v2.2.2 | :heavy_check_mark: |

:warning: **For all ofn-install tasks make sure you update your local repos ofn-install and ofn-secrets.**

### Provisioning

To provision you just need to run the following command. Unfortunately, there's no way to provision multiple servers at the same time yet.
```
ansible-playbook playbooks/provision.yml --limit=<host> -e "@../ofn-secrets/de-prod/secrets.yml" --ask-vault-pass
```

Note provisioning requires accessing the host's secrets file therefore they should be up to date as mentioned above.

### Deployment

To deploy a particular server run

```
ansible-playbook playbooks/deploy.yml --limit=au-prod -e "git_version=v2.2.2" --ask-vault-pass
```
Note deploys don't require access to secrets files.

#### Server groups

You can make is of the existing server groups to execute multiple deployments in parallel, so far only Europe. You can use it as follows:

```
ansible-playbook playbooks/deploy.yml --limit=europe -e "github_key=openfoodfoundation:v2.2.2"
```
