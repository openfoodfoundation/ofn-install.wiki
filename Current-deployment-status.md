| Timestamp `date -Iseconds`|Instance| Server                       | Version             |
|---------------------------|--------|------------------------------|---------------------|
| 2019-01-10T15:53:14+11:00 | AU     | prod2.openfoodnetwork.org.au | v1.25.0             |
| 2019-01-10T15:10:35+11:00 | DE     | openfoodnetwork.de           | v1.25.0             |
| 2019-01-10T15:32:53+11:00 | BE     | www.openfoodnetwork.be       | v1.25.0             |
| 2019-01-31T13:59:53+11:00 | CA     | openfoodnetwork.ca           | v1.26.0             |
| 2019-01-10T13:20:32+00:00 | ES     | katuma.org                   | v1.25.0             |
| 2019-01-10T15:20:42+01:00 | FR     | openfoodfrance.org           | v1.25.0             |
| 2019-01-10T18:39:44-06:00 | US     | openfoodnetwork.net          | v1.25.0             |
| 2019-02-01T23:57:42+00:00 | UK     | openfoodnetwork.org.uk       | v1.26.0             |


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
