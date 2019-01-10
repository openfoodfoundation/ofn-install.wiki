| Timestamp `date -Iseconds`|Instance| Server                           | Version             |
|---------------------------|--------|----------------------------------|---------------------|
| 2019-01-10T15:53:14+11:00 | AU     | [prod2.openfoodnetwork.org.au](prod2.openfoodnetwork.org.au) | v1.25.0             |
| 2019-01-10T15:10:35+11:00 | DE     | [openfoodnetwork.de](openfoodnetwork.de)           | v1.25.0             |
| 2019-01-10T15:32:53+11:00 | BE     | www.openfoodnetwork.be           | v1.25.0             |
| 2019-01-10T15:42:12+11:00 | CA     | [openfoodnetwork.ca]()           | v1.25.0             |
| 2019-01-10T13:20:32+00:00 | ES     | [katuma.org]()                   | v1.25.0             |
| 2019-01-10T15:20:42+01:00 | FR     | [openfoodfrance.org]()           | v1.25.0             |

TODO:
* UK
* US

### Deploy command examples

#### Australia
```
git push production v1.25.0:master
```

#### Germany
```
(cd ../ofn-de-secrets && git pull)
ansible-playbook playbooks/provision.yml --limit=de-prod -e "@../ofn-de-secrets/production.yml" --ask-vault-pass
ansible-playbook playbooks/deploy.yml --limit=de-prod -e "@../ofn-de-secrets/production.yml" --ask-vault-pass
```

#### Belgium
```
scp ofn-admin@openfoodnetwork.be:secrets.yml inventory/host_vars/www.openfoodnetwork.be/
ansible-playbook playbooks/deploy.yml --limit=be-prod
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

