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

## HappyApps

[HappyApps](https://happyapps.io/) is an alternative to Wormly for server monitoring. You can sign up for a free account there which should be enough for our current needs. Once you have an account the configuration is quite simple:

- Go to "Checks" and add two new entries. The first should be **Type:** `Web Check`, **Affects Availability:** yes (checked), **Web URL:** [your production homepage]. Under **Text to Match** you can add a piece of text from your homepage to be checked, such as "Interested in getting on the Open Food Network?" from the banner. Under **Headers** add an entry with **Header Name:** `Status`, **Value:** `200 OK`.
- The second should be **Type:** Web Check, **Affects Availability:** no (uncheck it), and the **Web URL** will be your domain followed by `/api/status/job_queue`, e.g: `https:/openfoodnetwork.org.uk/api/status/job_queue`. Under **Text to Match**, add: `{"alive":true}`. You should check this endpoint URL before hand to see if it's working.
- Go to the "Apps" section and add _two_ apps, and add each check to one app. The name you assign to these will be displayed in any alerts, so make sure the names are descriptive, e.g. make an app called "UK DelayedJob" and assign the delayed job Check you created in the first step.
- Go to the Admin tab to add any email contacts to receive alerts. At this point you can create a Slack integration as well. Go to: https://openfoodnetwork.slack.com/apps/manage/custom-integrations and click through "Incoming Webhooks" and "Add an integration". Choose a channel, or create a new one for your instance's alerts, e.g. `#uk-monitoring`. The page will then give you a Slack Webhook URL once it's set up. Go back to HappyApps and add a new contact under Admin / Contacts, alongside any email contacts. You can then paste the Slack Webhook URL in there and save as a new contact.
- Go to the "Alert Rules" section in the Admin tab and set the default rule to alert on all apps/checks. Here you can choose "Add Recipients" and add each of the contacts you have created.
- You can also add any number of users to HappyApps that con log in or configure the alerts under Admin / Users.

## Monit

Monit is configured to check that delayed job is running. See [here](https://github.com/openfoodfoundation/openfoodnetwork/wiki/Delayed-job) for more info.

