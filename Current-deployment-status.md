Ordered by timezone, not considering seasonal adjustments. If there are multiple zones we guess the zone with the most users.

|Timezone|Instance| Server                              | Version | Timestamp `date -Iseconds`|
|--------|--------|-------------------------------------|---------|---------------------------|
| UTC+11 | AU     | http://prod2.openfoodnetwork.org.au | v1.25.0 | 2019-01-10T15:53:14+11:00 |
| UTC+01 | DE     | http://openfoodnetwork.de           | v1.26.1 | 2019-02-12T15:51:32+11:00 |
| UTC+01 | BE     | http://www.openfoodnetwork.be       | v1.25.0 | 2019-01-10T15:32:53+11:00 |
| UTC+01 | FR     | http://openfoodfrance.org           | v1.26.1 | 2019-02-11T17:50:01+01:00 |
| UTC+01 | ES     | http://katuma.org                   | v1.26.1 | 2019-02-11T16:42:56+00:00 |
| UTC+00 | UK     | http://openfoodnetwork.org.uk       | v1.26.1 | 2019-02-11T16:43:45+00:00 |
| UTC-05 | CA     | http://openfoodnetwork.ca           | v1.26.0 | 2019-01-31T13:59:53+11:00 |
| UTC-05 | US     | http://openfoodnetwork.net          | v1.26.1 | 2019-02-11T21:40:47-06:00 |


### Deploy command examples

#### Australia
```
git push production v1.25.0:master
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

#### Canada
```
git push canada v1.25.0:master
```

#### Katuma
```
ansible-playbook playbooks/deploy.yml --limit es-prod --ask-vault-pass -e "github_key=openfoodfoundation:tags/v1.25.0 @../katuma_secrets/production.yml"
```

#### FR

ssh to server and update tag in /home/ofn-admin/secrets.yml

     git_version: v1.25.0

back to local run:
```
ansible-playbook playbooks/deploy.yml --limit fr-prod -e "github_key=openfoodfoundation:tags/v1.25.0 @/home/ofn-admin/secrets.yml"
```

#### UK
```
scp ofn-admin@openfoodnetwork.org.uk:secrets.yml inventory/host_vars/www.openfoodnetwork.org.uk/
ansible-playbook playbooks/deploy.yml --limit=uk-prod -e "git_version=v1.26.0"
