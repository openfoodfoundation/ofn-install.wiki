
The OFN can act as *Single-Sign-On* (SSO) provider for [Discourse]. So if you have a Discourse instance running somewhere, you can activate SSO so that users can login with their OFN account. There will also be a *Notices* link in the OFN menu that links to the Discourse instance. Enterprise users will be logged in automatically and admin users gain admin privileges on Discourse as well. Other users need to verify their email address with Discourse before they can log in.

## Configure OFN for Discourse SSO

Edit `config/application.yml` on your server and add these two variables:
```yml
# SingleSignOn login for Discourse
#
# DISCOURSE_SSO_SECRET should be a random string. It must be the same as provided to your Discourse instance.
DISCOURSE_SSO_SECRET: ""
#
# DISCOURSE_URL must be the URL of your Discourse instance.
DISCOURSE_URL: "https://noticeboard.openfoodnetwork.org.au"
```

## Activate SSO in Discourse

* Login as admin to Discourse and go to the login settings.
* Tick the checkbox *enable_sso*.
* Enter the *sso_url*. It is your OFN URL plus "/discourse/sso", for example: `https://openfoodnetwork.org.au/discourse/sso`.
* Enter the *sso_secret* you put into your application.yml file.

There are more details of the [SSO for Discourse] implementation on Discourse Meta.

[Discourse]: http://www.discourse.org/
[SSO for Discourse]: https://meta.discourse.org/t/official-single-sign-on-for-discourse/13045

## Development

This feature is available since [version 1.5](https://github.com/openfoodfoundation/openfoodnetwork/releases/tag/v1.5.0).

Discuss this feature in the [community forum](http://community.openfoodnetwork.org/t/community-forum-for-ofn/450).
