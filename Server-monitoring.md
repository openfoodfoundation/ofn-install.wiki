## Wormly

[Wormly](https://www.wormly.com/) is used for basic HTTP checks to verify that some sites are alive. 
That includes alerts via SMS when a server is down. Here are some examples of the Australian configuration:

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

It appears that the Australian account has more room to make more checks if needed.

## New Relic

All managed instances are monitored by [New Relic](https://newrelic.com/). Application Performance Monitoring (APM) is only activated for au-prod because it slows down server response times by 30% and our plan may not allow for all the data of all instances.

Alerts are set up for three infrastructure conditions:

* Host not responding - selected hosts only, you need to add new hosts to this.
* Memory almost full - all hosts (90%)
* Disk almost full - all hosts (90%)

We have also tried HTTP checks with Synthetic Monitoring, but are currently limited to 500 checks/month on the Free tier, so can't meaningfully test for uptime with it.

Notifications go to Slack channel `#devops-alerts`. You can also set up your email or mobile phone app to receive notifications.

We currently use the Free tier.

### Non-profit entitlements
Our account has not-for-profit status through the Open Food Foundation in Australia. But we currently don't make use of the non-profit entitlements of a Standard Plan. We can request pricing through this page: https://newrelic.com/social-impact/signup.

We considered what we could get for the included 10k checks/month, it would be enough to:
* check 13 websites every hour, or 
* 6 (core instance) websites every half-hour.

## ~~Uptime Kuma~~

In the past we used Uptime Kuma to check availability, which was hosted on Cloudron.

## ~~Datadog~~

We used Datadog for several years but it got too expensive because they charge per host and each country has its own server. So we switched to [New Relic](#new-relic).