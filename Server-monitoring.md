## New Relic

The `newrelic` gem should already be installed. If you set the variable `newrelic_key` in your vars file, everything should work already and you see the application in your New Relic account.

If your application still needs to be configured, you can download the configuration file `newrelic.yml` from your New Relic account and place it into `~/apps/openfoodnetwork/current/config/newrelic.yml` on your server.

Then restart unicorn:
```sh
service unicorn_openfoodnetwork restart
```

## Wormly

[Wormly](https://www.wormly.com/) is used for basic monitoring to verify a site is alive. The Australian team maintains a shared account.


## Monit

Monit is configured to check that delayed job is running. See [here](https://github.com/openfoodfoundation/openfoodnetwork/wiki/Delayed-job) for more info.

