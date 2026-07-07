## Globally managed instances
These are the instances managed by the global team. This list may not be up to date, please update if you are aware of any differences.
Ordered by timezone, not considering seasonal adjustments. If there are multiple zones we guess the zone with the most users.

Scroll down for more details on each server below. If you have access, New Relic also has a helpful up to date [list of hosts](https://one.eu.newrelic.com/infra/infrastructure/hosts?account=4028699&duration=1800000&state=9f750480-47ae-02d4-da50-8ac088117092).

You can also gather up to date info using ansible, for example:
```
ansible all_prod -u openfoodnetwork -a "lsb_release -d"
```

|Timezone| ID  | Address                             |
|--------|-----|-------------------------------------|
| UTC+12 | NZ  | https://openfoodnetwork.org.nz/ |
| UTC+10 | AU  | https://openfoodnetwork.org.au/ |
| UTC+05:30| IN| https://openfoodnetwork.in/ |
| UTC+02 | FI  | https://openfoodnetwork.fi          |
| UTC+01 | DE  | https://openfoodnetwork.de          |
| UTC+01 | BE  | https://openfoodnetwork.be      |
| UTC+01 | FR  | https://coopcircuits.fr/        |
| UTC+01 | ES  | https://app.katuma.org              |
| UTC+01 | HU  | https://openfoodnetwork.hu/     |
| UTC+00 | UK  | https://openfoodnetwork.org.uk      |
| UTC+00 | IE  | https://openfoodnetwork.ie/     |
| UTC-05 | CA  | https://openfoodnetwork.ca          |
| UTC-05 | US  | https://openfoodnetwork.net         |

We have other instances managed by local teams, e.g. BR, CH etc. These instances may not be running the same/latest versions.

## Server specs

Here are the specifications of some of the servers currently running OFN.

### Production servers

#### Australia
<details><br>
 
Main contact: [mkllnk](https://github.com/mkllnk/)

##### prod4.openfoodnetwork.org.au

* URL: https://openfoodnetwork.org.au
* Provider: Rimu hosting VPS with SSD
* CPU: 4 x Intel(R) Xeon(R) CPU E5-2630 v2 @ 2.60GHz
* CPU benchmark: total time: 10.0011s, event min: 0.00ms
* Memory: 11.9GB + 1GB swap
* Operating System: Ubuntu 20.04 LTS
* Monthly transfer: ~ 121 GB (before on AWS we got this breakdown: 31 GB visitor traffic + 30 GB backups + 20 GB assets on S3)
* Image hosting: Amazon S3
* Backups: Amazon S3 (every 4 hours)
* Email: Gmail (orders@openfoodnetwork.org.au)
* Payments: Stripe
* Maps: Google Maps
* Additional services: 
   1. Discover Regenerative API caching (see `/etc/nginx/sites-enabled/discover-api.conf`, eg [producers](https://api.regenerative.org.au/webhook/regen/producers))
   2. `10  0 10   *   *   /home/openfoodnetwork/create-montly-csv.sh`
   3. `*/15 * *   *   *   /home/openfoodnetwork/order_cycle_producer_csv.sh`

</details>

#### UK

<details><br>

Main contact: [Garethe](https://github.com/raggedstaff)

##### production18

* URL: https://openfoodnetwork.org.uk
* Provider: Infomaniak
* Location: Satigny
* CPU: 6 CPU
* Operating System: Ubuntu 20.04 lts 64-bits
* Memory: 18GB
* Disk: 250 GB
* Image hosting: Amazon S3
* Backups: Amazon S3 (every 4 hours)
* Email: Sendgrid
* Payments: Stripe, Paypal
* Monitoring: Wormly
* Other services: Bugsnag, Zapier

Note: Redis version [is pinned](https://github.com/openfoodfoundation/ofn-install/pull/937#issuecomment-2359661868): `/etc/apt/preferences.d/redislabs-ubuntu-redis-focal`
</details>

#### Canada

<details><br>

Main contact: [David-OFN-CA](https://github.com/David-OFN-CA)

* URL: https://openfoodnetwork.ca/
* Provider: DigitalOcean
* CPU: 4 vCPUs
* Memory: 8 GB
* Disk: 160 GB 
* Operating System: Ubuntu 20.04
* Image hosting: local
* Backups: none
* Email: Google SMTP Relay
* Payments: Stripe
* Monitoring: New Relic, Wormly, Bugsnag
* Additional services: Waterloo API caching (see `/etc/nginx/sites-enabled/discover-api.conf`, eg [assurance_partners](https://api.waterlooregionfood.ca/webhook/regen_CAN/assurance_partners))

</details>

#### France

<details><br>

Main contact: [François Turbelin ](https://github.com/orgs/openfoodfoundation/people/pacodelaluna)

* URL: https://www.coopcircuits.fr
* Provider: OVH - VPS vps2020-elite-8-16-160
* CPU: 8 x Intel Core Processor (Haswell, no TSX) @ 3.1GHz
* CPU benchmark: ~total time: 7.8870s, event min: 0.79ms~
* Memory: 16GB + 1GB swap
* Operating System: Ubuntu 20.04
* Monthly transfer: Good question
* Image hosting: Amazon S3
* Backups: Amazon S3 (every day)
* Email: Sendgrid
* Payments: Stripe
* Monitoring: Kuma (uptime), Bugsnag (errors), DataDog (resources), Matomo (data)

</details>

#### Katuma (aka es_prod)

<details><br>

Main contact: @Eugeni [info@katuma.org](mailto:info@katuma.org)

* URL: https://app.katuma.org/
* Provider:
* CPU: 4
* Memory: 7.57G
* Operating System: Ubuntu 24.04.2 LTS (GNU/Linux 6.8.0-62-generic x86_64)
* Monthly transfer: 
* Image hosting: local
* Backups: Amazon S3 katuma-production-backups
* Email: Postmarkapp
* Payments: Stripe

</details>

#### US

<details><br>

Main contact: [Laurie Wayne](https://github.com/orgs/openfoodfoundation/people/lauriewayne)

* URL: https://openfoodnetwork.net/ 
* Provider: Digital Ocean
* CPU: 4
* Memory: 8 GB
* Operating System: Ubuntu 20.04
* Monthly transfer: 
* Image hosting: S3
* Backups: S3
* Email: Sendgrid
* Payments: Stripe connect, Paypal

</details>

#### IN

<details><br>

* URL: https://openfoodnetwork.in/
* Provider: AWS ec2 30GB m6i.xlarge ami-0c011873ab2445182

</details>

#### Germany (DE)

<details><br>

Main contact: [Konrad](https://github.com/drummer83)

* URL: https://openfoodnetwork.de
* Provider: Hetzner
* Location: Nuremberg
* CPU: 2 vCPU
* Operating System: Ubuntu 20.04
* Memory: 4 GB
* Disk: 40 GB
* Image hosting: Local
* Backups: None
* Email: Sendgrid
* Payments: Stripe, Paypal
* Monitoring: Wormly
* Other services: Bugsnag

</details>



#### Belgium

<details><br>

Main Contact: [Francois](https://github.com/pacodelaluna)

* URL: https://openfoodnetwork.be/
* Provider: OVH VPS
* Location: Gravelines (France)
* CPU: Intel Haswell 2GHz x4
* Memory: 8 Gb
* Disk: 80GB NVMe
* Operating System: Ubuntu 24.04.4 LTS
* Monthly transfer: Unmetered
* Image hosting: OVH Object Storage
* Backups: OVH Object Storage
* Email: SendGrid
* Payments: Stripe
* Monitoring: Bugsnag, DataDog
* Other services: Matomo

</details>

### Staging servers

#### AU

<details>

##### staging.openfoodnetwork.org.au

* URL: https://staging.openfoodnetwork.org.au
* CPU: 1 x Intel(R) Xeon(R) CPU E5620 @ 2.40GHz
* CPU benchmark: total time: 11.1628s, event min: 1.09ms
* Memory: 2GB + 640MB swap
* Provider: Rimu hosting
* Operating System: Ubuntu 20.04
* Monthly transfer: ?
* Image hosting: local
* Backups: none
* Email: Gmail

</details>

#### UK

<details>

##### staging.openfoodnetwork.org.uk

Main contact: [Garethe](https://github.com/raggedstaff)

* URL: https://staging.openfoodnetwork.org.uk/
* CPU: 4x VCPU
* Memory: 8 GB
* Disk: 166 GB
* Provider: Infomaniak
* Operating System: Ubuntu 20.04.6 LTS with Ubuntu Pro Livepatch (Garethe's account)
* Other services: Suricata (provisioned from ofn-security), 
* Email: Sendgrid (hello@staging.openfoodnetwork.org.uk)

Note: Redis version [is pinned](https://github.com/openfoodfoundation/ofn-install/pull/937#issuecomment-2359661868): `/etc/apt/preferences.d/redislabs-ubuntu-redis-focal`
</details>

#### FR

<details><br>

Main Contact: [Francois](https://github.com/pacodelaluna)

* URL: https://staging.coopcircuits.fr
* Provider: OVH VPS
* Location: Milano (Italia)
* CPU: Intel Haswell 2GHz x4
* Memory: 8 Gb
* Disk: 80GB NVMe
* Operating System: Ubuntu 24.04.4 LTS
* Monthly transfer: Unmetered
* Image hosting: OVH Object Storage
* Backups: OVH Object Storage
* Email: SendGrid
* Payments: Stripe
* Monitoring: Nginx, Rails logs

</details>

### Other servers

#### Norway

<details><br>

Main contact: [Sigmund Petersen ](https://github.com/sigmundpetersen)

#### Production

* URL: https://openfoodnetwork.no/
* Provider: DigitalOcean
* CPU: 2
* Memory: 4GB
* Operating System: Ubuntu 14.04

</details>

#### Mexico

<details><br>

Main contact: ?

##### Staging

* URL: ?
* CPU: 2
* Memory: 3GB
* Provider: [Ecobytes](https://ecobytes.net/)
* Operating System: Ubuntu 16.04.1 LTS (in [LXD](https://linuxcontainers.org/lxd/introduction/) container)

</details>

### Finland

<details>

#### Production

Main Contact: [jarihu](https://github.com/jarihu/)

##### Server name

* URL: https://www.openfoodnetwork.fi
* Provider: Hetzner
* CPU: 4
* Memory: 8GB
* Operating System: Ubuntu 24.04

</details>


### Template

Please add your. Here are some hints how to gather the data.

<details>

#### Example

Main Contact: [mkllnk](https://github.com/mkllnk/)

##### Server name

* URL: https://www.example.org
* Provider: The person set up the server should know
* CPU: `cat /proc/cpuinfo`
* CPU benchmark: `sysbench --test=cpu --cpu-max-prime=10000 run`
* Memory: `free`
* Operating System: `lsb_release -a`
* Monthly transfer: Look at your bills or your control panel. There is also some software to track this, but you have to install it first and then collect data for a while.
* Image hosting: local or Amazon S3
* Backups: none, local ore Amazon S3
* Email: SendGrid, Mandrill, Gmail, custom, ...
* Payments: which payment gateways do you use?

</details>
