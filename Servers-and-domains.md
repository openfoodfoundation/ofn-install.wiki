## Domains

It is recommended to use `www` for the production domain and have the bare domain redirect to it. See "[Why use www?](http://www.yes-www.org/why-use-www/)" for more information.

## Server specifications

The Open Food Network is still developing quickly and the server requirements change from time to time. Here are the specifications of servers currently running OFN. We observed that updating your OFN version can use more than 2GB in total and that uploading large images can use more than 4GB on your server. But 2GB seem fine for normal operations.

### Australia

Main contact: [mkllnk](https://github.com/mkllnk/)

#### Production

##### prod2.openfoodnetwork.org.au

* URL: https://openfoodnetwork.org.au
* CPU: 4 x Intel(R) Xeon(R) CPU E5-2620 v3 @ 2.40GHz
* CPU benchmark: total time: 13.0084s, event min: 1.29ms
* Memory: 7.5GB + 1GB swap
* Provider: Rimu hosting VPS with SSD
* Operating System: Ubuntu 16.04.3 LTS
* Monthly transfer: ~ 100 GB (before on AWS we got this breakdown: 31 GB visitor traffic + 30 GB backups + 20 GB assets on S3)
* Image hosting: Amazon S3
* Backups: Amazon S3 (every 4 hours)
* Email: Gmail (orders@openfoodnetwork.org.au)
* Payments: Stripe

#### Staging

##### staging.openfoodnetwork.org.au

* URL: https://staging.openfoodnetwork.org.au
* CPU: 1 x Intel(R) Xeon(R) CPU E5620 @ 2.40GHz
* CPU benchmark: total time: 11.1628s, event min: 1.09ms
* Memory: 2GB + 640MB swap
* Provider: Rimu hosting
* Operating System: Ubuntu 16.04.5 LTS
* Monthly transfer: ?
* Image hosting: local
* Backups: none
* Email: Gmail

### UK

Main contact: [Matt-Yorkley](https://github.com/Matt-Yorkley)

#### Production

##### production18

* URL: https://openfoodnetwork.org.uk
* CPU: 4x Intel(R) Xeon(R) CPU E5-2650L v3 @ 1.80GHz
* Memory: 8GB
* Provider: Digital Ocean
* Operating System: Ubuntu 16.04.4
* Image hosting: Amazon S3
* Backups: Amazon S3 (every 4 hours)
* Email: Sendgrid
* Payments: Stripe, Paypal
* Monitoring: HappyApps
* Other services: Bugsnag, Skylight, Zapier

#### Staging

##### staging.openfoodnetwork.org.uk

* URL: https://staging.openfoodnetwork.org.uk/
* CPU: 4x Intel(R) Xeon(R) CPU E5-2630L v2 @ 2.40GHz
* Memory: 8GB
* Provider: Digital Ocean
* Operating System: Ubuntu 16.04

### Canada

Main contact: [mkllnk](https://github.com/mkllnk/)

* URL: https://openfoodnetwork.ca/
* CPU: 2 x Intel(R) Xeon(R) CPU E5-2630L v2 @ 2.40GHz
* Memory: 4 GB
* Provider: DigitalOcean
* Operating System: Ubuntu 14.04


### France

Main contact: [François Turbelin ](https://github.com/orgs/openfoodfoundation/people/pacodelaluna)

#### Production

* URL: https://openfoodfrance.org
* CPU: 4 x Intel Core Processor (Haswell, no TSX) @ 3.1GHz - 
* CPU benchmark: total time: 7.8870s, event min: 0.79ms
* Memory: 8GB
* Provider: OVH - https://www.ovh.com - VPS 2016 Cloud 3
* Operating System: Ubuntu 16.04.5 LTS
* Monthly transfer: Good question
* Image hosting: Amazon S3
* Backups: Amazon S3 (every day)
* Email: Sendgrid
* Payments: Stripe
* Monitoring: HappyApps (uptime), Bugsnag (errors), Skylight (resources)

#### Staging

* URL: https://staging.openfoodfrance.org (DOWN - Work in progress)
* CPU: 1 x Intel Core Processor (Haswell, no TSX) @ 2.4GHz - 4096 KB cache
* CPU benchmark: total time: 12.4690s, event min: 1.34ms
* Memory: 4GB
* Provider: OVH - https://www.ovh.com - VPS 2016 SSD 2
* Operating System: Ubuntu 14.04.5 LTS
* Monthly transfer: Not much
* Image hosting: Local
* Backups: None
* Email: Sendgrid
* Payments: Stripe
* Monitoring: logs


### Norway

Main contact: [Sigmund Petersen ](https://github.com/sigmundpetersen)

#### Production

* URL: https://openfoodnetwork.no/
* CPU: 2
* Memory: 4GB
* Provider: DigitalOcean
* Operating System: Ubuntu 14.04

### Katuma

Main contact: [Pau Pérez Fabregat](https://github.com/orgs/openfoodfoundation/people/sauloperez)

#### Production

* URL: https://alpha.katuma.org/ (I hope soon https://app.katuma.org/)
* CPU: Intel(R) Atom(TM) CPU  C2750  @ 2.40GHz
* CPU benchmark: `sysbench --test=cpu --cpu-max-prime=10000 run`
* Memory: 2 GB
* Provider: Scaleway
* Operating System: Ubuntu 16.04.1 LTS
* Monthly transfer: 
* Image hosting: local
* Backups: none
* Email: Mandrill
* Payments: which payment gateways do you use? none. People only by cash for now.

#### Staging

* URL: https://staging.katuma.org
* CPU: Intel(R) Atom(TM) CPU C3955 @ 2.10GHz
* CPU benchmark: `sysbench --test=cpu --cpu-max-prime=10000 run`
* Memory: 4 GB
* Provider: Scaleway
* Operating System: Ubuntu 16.04.1 LTS
* Monthly transfer: 
* Image hosting: local
* Backups: none
* Email: Mandrill
* Payments: which payment gateways do you use? none. People only by cash for now.

### Mexico

Main contact: ?

#### Staging

* URL: ?
* CPU: 2
* Memory: 3GB
* Provider: [Ecobytes](https://ecobytes.net/)
* Operating System: Ubuntu 16.04.1 LTS (in [LXD](https://linuxcontainers.org/lxd/introduction/) container)

### Template

Please add your. Here are some hints how to gather the data.

#### Example

Main Contact: [mkllnk](https://github.com/mkllnk/)

##### Server name

* URL: https://www.example.org
* CPU: `cat /proc/cpuinfo`
* CPU benchmark: `sysbench --test=cpu --cpu-max-prime=10000 run`
* Memory: `free`
* Provider: The person set up the server should know
* Operating System: `lsb_release -a`
* Monthly transfer: Look at your bills or your control panel. There is also some software to track this, but you have to install it first and then collect data for a while.
* Image hosting: local or Amazon S3
* Backups: none, local ore Amazon S3
* Email: SendGrid, Mandrill, Gmail, custom, ...
* Payments: which payment gateways do you use?

