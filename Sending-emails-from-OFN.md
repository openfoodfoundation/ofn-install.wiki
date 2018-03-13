To properly configure OFN we need to be able to send emails from the application using an SMTP server.

1. Create an account in an SMTP service provider like [SendGrid](https://sendgrid.com/), [Mandrill](https://mandrillapp.com), etc.
2. Register your domain in the SMTP provider following its specific documentation
3. Create a new mail method in OFN visiting `/admin/mail_methods` and clicking on ➕ **New mail method** button
4. Select the appropriate environment from the list
5. Check `Enable mail sending`
6. Set `Send mails as` as your domain email like `no-reply@ofn.coop`
7. Set `SMTP domain` as your domain like `ofn.coop`
8. Set `SMTP mail host` as your SMTP provider host like `smtp.mandrillapp.com`
9. Set `SMTP port` as suggested by your SMTP provider like `587`
10. Set `Secure connection type` to `None`
11. Set `SMTP authentication type` to `login`
12. Set `SMTP username` with your SMTP username
13. Set `SMTP password` to your SMTP provider API key
14. Save

## Test
1. Click on ✉️ icon on the right of the recently created mail method
2. A green banner on the top should appear communicating that a test email has been sent to the super admin email address (`spree@example.com` by default in development)
3. Check your email to ensure that the email has been sent (check SPAM folder also)

## Troubleshooting
### Test email shows an error
Probably the SMTP settings are not correct or the SMTP provider is not able to send emails. Check the logs in the SMTP provider service for errors.
### Test email works but other emails don't get sent (signup, etc.)
In `/admin/mail_methods`, on the right of each mail method listed there is a "send test email" button with an ✉️ icon. This button will send an email to the super admin and it's useful to test the SMTP configuration BUT keep in mind that it will not send the email using `delayed_job`. This is important since you may receive the test email but if for whatever reason the `delayed_job` process is not running all the other email will not get sent. Check that the `delayed_job` process is running.

### I need to send emails from staging server
Many email services will not allow registering email accounts for sub-domains like `info@staging.ofn.coop`. The workaround is to use the same email account as in production (e.g. `info@ofn.coop`) and use a different API key. In this way, you'll be able to send emails from the same address but filter the SMTP logs by API key.