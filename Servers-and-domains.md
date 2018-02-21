## Domains

It is recommended to use `www` for the production domain and have the bare domain redirect to it. See "[Why use www?](http://www.yes-www.org/why-use-www/)" for more information.

## Server specifications

The Open Food Network is still developing quickly and the server requirements change from time to time. Here are the specifications of servers currently running OFN. We observed that updating your OFN version can use more than 2GB in total and that uploading large images can use more than 4GB on your server. But 2GB seem fine for normal operations.

### Australia

#### Production

* name: ip-10-244-3-155, openfoodnetwork.org.au
* CPU: 4 x Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz
* [CPU benchmark](#example): total time: 10.5587s, event min: 1.05ms
* Memory: 7.5GB + 1GB swap
* Provider: Amazon c3.xlarge
* Operating System: Ubuntu 14.04
* Monthly transfer: ~ 81 GB (31 GB visitor traffic + 30 GB backups + 20 GB assets on S3)

#### Production

* name: prod2.openfoodnetwork.org.au
* CPU: 4 x Intel(R) Xeon(R) CPU E5-2620 v3 @ 2.40GHz
* CPU benchmark: total time: 13.0084s, event min: 1.29ms
* Memory: 7.5GB + 1GB swap
* Provider: Rimu hosting VPS with SSD
* Operating System: Ubuntu 16.04.3 LTS
* Monthly transfer: ?

#### Staging

* CPU: 2 x Intel(R) Xeon(R) CPU E5-2630 0 @ 2.30GHz
* Memory: 2GB + 4GB swap
* Operating System: Ubuntu 12.04

### UK

#### Production

* CPU: 2
* Memory: 8GB
* Provider: Digital Ocean
* Operating System: Ubuntu 12.04

#### Staging

* CPU: 2
* Memory: 2GB
* Provider: Digital Ocean
* Operating System: Ubuntu 12.04

### Canada

* CPU: 2 x Intel(R) Xeon(R) CPU E5-2630L v2 @ 2.40GHz
* Memory: 2GB
* Provider: DigitalOcean


### France

#### Production

* CPU: 1
* Memory: 2GB
* Provider: OVH
* Operating System: Ubuntu 14.04

#### Staging

* CPU: 1
* Memory: 4GB
* Provider: OVH
* Operating System: Ubuntu 14.04

### Norway

#### Production

* CPU: 2
* Memory: 2GB
* Provider: DigitalOcean
* Operating System: Ubuntu 14.04


### Mexico

#### Staging
* CPU: 2
* Memory: 3GB
* Provider: [Ecobytes](https://ecobytes.net/)
* Operating System: Ubuntu 16.04.1 LTS (in [LXD](https://linuxcontainers.org/lxd/introduction/) container)

### Template

Please add your. Here are some hints how to gather the data.

#### Example

* Name: www.example.org
* CPU: `cat /proc/cpuinfo`
* CPU benchmark: `sysbench --test=cpu --cpu-max-prime=10000 run`
* Memory: `free`
* Provider: The person set up the server should know
* Operating System: `lsb_release -a`
* Monthly transfer: Look at your bills or your control panel. There is also some software to track this, but you have to install it first and then collect data for a while.

