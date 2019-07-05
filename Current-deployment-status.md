Ordered by timezone, not considering seasonal adjustments. If there are multiple zones we guess the zone with the most users.

|Timezone| ID     | Server                              | Version | globally managed |
|--------|--------|-------------------------------------|---------|------------------|
| UTC+11 | AU     | http://prod2.openfoodnetwork.org.au | v1.31.0+[patch](https://github.com/openfoodfoundation/openfoodnetwork/pull/3824) | :stop_sign: Maikel |
| UTC+01 | DE     | http://openfoodnetwork.de           | v2.1.0  | :heavy_check_mark: |
| UTC+01 | BE     | http://www.openfoodnetwork.be       | v2.1.0  | :heavy_check_mark: |
| UTC+01 | FR     | http://openfoodfrance.org           | v1.31.0 | :heavy_check_mark: |
| UTC+01 | ES     | http://app.katuma.org               | v2.1.0  | :heavy_check_mark: |
| UTC+01 | NO     | http://openfoodnetwork.no           | v1.23.0 | :stop_sign: Sigmund |
| UTC+00 | UK     | http://openfoodnetwork.org.uk       | v1.31.0 | :heavy_check_mark: |
| UTC-05 | CA     | http://openfoodnetwork.ca           | v2.1.0  | :heavy_check_mark: |
| UTC-05 | US     | http://openfoodnetwork.net          | v1.31.0 | :heavy_check_mark: |


### Deploy command examples

#### Australia

This server was provisioned with ofn-install in February 2018. It has not been updated (re-provisioned) in a long time. The current status is documented on the [[Australia]] page. Deployments are executed by a Git post-receive hook which is simply triggered by pushing the desired commit to the server:
```
git push openfoodnetwork@prod2.openfoodnetwork.org.au:apps/openfoodnetwork/current v1.30.0:master
```

#### Germany
```
(cd ../ofn-de-secrets && git pull)
ansible-playbook playbooks/provision.yml --limit=de-prod -e "@../ofn-de-secrets/production.yml" --ask-vault-pass
ansible-playbook playbooks/deploy.yml --limit=de-prod -e "@../ofn-de-secrets/production.yml" -e "git_version=v1.25.0" --ask-vault-pass
```
#### Belgium
```
scp ofn-admin@openfoodnetwork.be:secrets.yml inventory/host_vars/www.openfoodnetwork.be/
ansible-playbook playbooks/deploy.yml --limit=be-prod -e "git_version=v1.25.0"
```

#### FR

ssh to server and update tag in /home/ofn-admin/secrets.yml

     git_version: v1.25.0

back to local run:
```
ansible-playbook playbooks/deploy.yml --limit fr-prod -e "github_key=openfoodfoundation:tags/v1.25.0 @/home/ofn-admin/secrets.yml"
```

#### Katuma
```
ansible-playbook playbooks/deploy.yml --limit es-prod --ask-vault-pass -e "github_key=openfoodfoundation:tags/v1.25.0 @../katuma_secrets/production.yml"
```

#### UK
```
ansible-playbook playbooks/deploy.yml --limit=uk-prod -e "git_version=v1.26.0 @../ofn-secrets/uk-prod/secrets.yml"
```

#### Canada
```
ansible-playbook playbooks/deploy.yml --limit=ca-prod -e "git_version=v1.26.0 @../ofn-secrets/ca-prod/secrets.yml"
```

#### US
```
scp ofn-admin@openfoodnetwork.net:tmp/secrets.yml inventory/host_vars/openfoodnetwork.net/
ansible-playbook playbooks/deploy.yml --limit=us-prod -e "git_version=v1.25.0"
```
