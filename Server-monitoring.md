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

## New Relic
In the past we used Datadog, we are now trialling [New Relic](https://newrelic.com/).

This is used for advanced monitoring of server statistics and could potentially be set up for Slack alerts.

## Uptime Kuma

Simple availability checker: https://kuma.openfoodnetwork.org.uk/status/global

## Datadog

We used Datadog for several years but it got too expensive because they charge per host and each country has its own server. So we switched to [New Relic](#new-relic).