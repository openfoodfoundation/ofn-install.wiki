## Clone ofn_deployment

Clone this project to create a local copy.

## Setup vars.yml file

The playbooks use values set in the `vars.yml` file to accomplish their tasks. Information includes such things as the specific domain name for your OFN system, the password to the database used by OFN, file names, paths, etc. If you haven't already created a `vars.yml` file, copy the provided `vars.yml.example` to `vars.yml` and fill in your site-specific variables:

`cp vars.yml.example vars.yml`

Then you must edit the `vars.yml` file and put in the values that are appropriate for your system and set-up.

If you're not familiar with YAML, read more at [the official YAML site.](http://www.yaml.org/). You can validate the syntax of your vars.yml file with the [Online YAML Parser.](http://yaml-online-parser.appspot.com)


## Seed data

If you don't want to use seed (initial) data specific to Australia, you need to provide your own country, state and postcode (a.k.a. suburb or zipcode) files for your location.

These are the files that are used for seed data:

* `db/default/spree/states.yml`
* `db/default/spree/countries.yml`
* `db/seeds.rb`
* `db/suburb_seeds.rb` - This suburbs data is not currently used but may be again in future. But don't spend too much time on it!

Look at the existing files in the `openfoodnetwork` repo for examples of how the files are used.

Put these seed files into a project that is named `i10n_<country-code>` as a convention, e.g. `i10n_gb`. The `i10n_repo` variable can be set to the git repo path, e.g. `https://github.com/openfoodfoundation/i10n_au.git`.


## SSL certificate files

For production and staging environments, you will need SSL certificates for the domain name.  (The domain name is specified in the `vars.yml` file.)

* Purchase a certificate from a provider.
* Create two text files: `ssl.crt` and `ssl.key`.
* In `ssl.crt` add the content of the certificate and chain bundle.
* In `ssl.key` add the content of the private key.

Note: the formatting of these text blocks must be that there are no spaces other than in the start/end lines and each line is 64 characters long.

* Put these in the `files` folder.

