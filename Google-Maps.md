In order to get the map in `/map` working you need to configure a Google Maps API key:

1. Create an account in https://console.developers.google.com
2. Create a new project
3. Create a new credential (API key)
4. Add the recently created credential to both [Javascript](https://console.developers.google.com/apis/api/maps_backend?project=_) and [Places](https://console.developers.google.com/apis/api/places_backend?project=_) libraries and enable them
5. Add the API key to the `secrets.yml` of your host, as showed in the [example](https://github.com/openfoodfoundation/ofn-install/blob/master/inventory/host_vars/_example.com/secrets.example.yml#L19)
6. Create a [billing account](https://console.cloud.google.com/project/_/billing/enable). Using Google Maps is not free.
7. Set up quotas for each API to avoid high bills.

### Security
In the credentials section, Google will show an :warning: icon since by default there are no restrictions on the API key. This is a security issue since anybody could steal your API key from you JS code in the browser and make calls to Google possibly stealing your API calls quota.

To avoid this you can add different kinds of restrictions, **but** keep in mind that probably the OFN instance you're setting up will be embedded in another website using another domain and IP. You'll probably need more control on who's embedding your OFN instance.