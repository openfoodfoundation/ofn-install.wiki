## Bugsnag

The `bugsnag` gem should already be installed. If you set the variable `bugsnag_key` in your vars file, everything should work already. You can test it by running the following command in the app directory on your server (normally `~/apps/openfoodnetwork/current`).

```sh
bundle exec rake bugsnag:test_exception RAILS_ENV=staging
## or:
# bundle exec rake bugsnag:test_exception RAILS_ENV=production
```

If you still need to configure Bugsnag, place the following content into the file `config/initializers/bugsnag.rb`:
```rb
Bugsnag.configure do |config|
  config.api_key = "your-api-key-from-the-bugsnag-website"
  config.notify_release_stages = %w(production staging)
  config.use_ssl = true
end
```

Then restart unicorn:
```sh
service unicorn_openfoodnetwork restart
```