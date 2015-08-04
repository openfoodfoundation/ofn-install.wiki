If you don't want to use seed (initial) data specific to Australia, you need to provide your own country, state and postcode (a.k.a. suburb or zipcode) files for your location.

These are the files that are used for seed data:

* `db/default/spree/states.yml`
* `db/default/spree/countries.yml`
* `db/seeds.rb`
* `db/suburb_seeds.rb` - This suburbs data is not currently used but may be again in future. But don't spend too much time on it!

Look at the existing files in the `openfoodnetwork` repo for examples of how the files are used.

Put these seed files into a project that is named `i10n_<country-code>` as a convention, e.g. `i10n_gb`. The `i10n_repo` variable can be set to the git repo path, e.g. `https://github.com/openfoodfoundation/i10n_au.git`.
