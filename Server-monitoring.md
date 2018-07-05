## New Relic

The `newrelic` gem should already be installed. If you set the variable `newrelic_key` in your vars file, everything should work already and you see the application in your New Relic account.

If your application still needs to be configured, you can download the configuration file `newrelic.yml` from your New Relic account and place it into `~/apps/openfoodnetwork/current/config/newrelic.yml` on your server.

Then restart unicorn:
```sh
service unicorn_openfoodnetwork restart
```

## Wormly

[Wormly](https://www.wormly.com/) is used for basic monitoring to verify a site is alive.
An account costs [AUD 25 per month](https://www.wormly.com/plans). That includes alerts via SMS when a server is down. Here are some examples of the Australian configuration:

- `https://openfoodnetwork.org.au` (check every 30 seconds, alert after 5 minutes)
  * Expected text: Food, unincorporated
  * Expected HTTP response: 200 OK
  * Min. SSL cert. validity (days): 5
- `https://openfoodnetwork.org.au/` (check every 12 hours, alert after 5 minutes)
  * Expected HTTP response: 200 OK
  * Min. SSL cert. validity (days): 20
- `https://openfoodnetwork.org.au/api/status/job_queue` (check every 2 minutes, alert after 5 minutes)
  * Expected text: {"alive":true}
  * Expected HTTP response: 200 OK

The different alert times are configured via alert groups. We have separate groups for delayed job and SSL/TLS certificates so that a dev doesn't freak out when a certificate will expire in 20 days. They then have time to fix the configuration.

## Monit

Monit is configured to check that delayed job is running. See [here](https://github.com/openfoodfoundation/openfoodnetwork/wiki/Delayed-job) for more info.

