## Bugsnag

We are using [Bugsnag](https://www.bugsnag.com/) to track bugs and errors. It's free for open source projects. Follow their [getting-started guide](https://docs.bugsnag.com/product/getting-started/) to sign up for an account.

The `bugsnag` gem is already part of the OFN bundle. You just need to set the variable `bugsnag_key` in your host's `secrets.yml` file and run the deployment playbook to activate error reporting to Bugsnag. You can test it by running the following command in the app directory on your server (normally `~/apps/openfoodnetwork/current`).

```sh
bundle exec rake bugsnag:test_exception RAILS_ENV=staging
## or:
# bundle exec rake bugsnag:test_exception RAILS_ENV=production
```

If you want to test it locally on your development computer, place the following content into the file `config/initializers/bugsnag.rb`:
```rb
Bugsnag.configure do |config|
  config.api_key = "your-api-key-from-the-bugsnag-website"
  config.notify_release_stages = %w(production staging development)
  config.use_ssl = true
end
```

### Slack integration

Once you have set up bugsnag on your server, you will need to integrate the slack channel from the bugsnag settings page. Choose settings > projects > 'your OFN project' > Integrations > Slack . To create a new integration you will need to confirm your identity (login) and choose a slack channel (#devops-notifications). Use the default notification settings in the configuration wizard and choose save.
