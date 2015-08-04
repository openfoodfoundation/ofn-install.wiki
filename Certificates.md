## Creating SSL certificate files

* Purchase a certificate from a provider.
* Create two text files: `ssl.crt` and `ssl.key`.
* In `ssl.crt` add the content of the certificate and chain bundle.
* In `ssl.key` add the content of the private key.

Note: the formatting of these text blocks must be that there are no spaces other than in the start/end lines and each line is 64 characters long.

## Configuring certificate files

For production and staging environments, you will need SSL certificates for the domain name.  (The domain name is specified in the `vars.yml` file.)  Specifically, you will need to provide these two files with these exact file names:

* `ssl.crt`
* `ssl.key`

Put these in the `files` folder.

