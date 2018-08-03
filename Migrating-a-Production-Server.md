This entry is WIP.

### Setting up the new server

Add a new entry in your copy of ofn-install in the `/inventory/hosts` file, and a new directory in `/inventory/host_vars/` for the new server. Follow the normal setup for Provisioning.

### Migrating custom assets

The current server may have custom assets such as instance-specific logos, or PDFs with the instance's Terms and Conditions in a localised language. These are generally located under two directories: `/home/openfoodnetwork/apps/openfoodnetwork/shared/system/` and `/home/openfoodnetwork/apps/openfoodnetwork/shared/system/assets/`.

You can use a recursive `scp` command to copy all files and subdirectories in each folder to the new server. The servers likely won't be able to connect to each other directly, so you can do the transfer with the `-3` flag, which copies the files via a connection with your local machine (as long as you have ssh access to both servers).

Example for copying the `/assets` folder from the recent french server migration, where the paths and users were different: 

```
scp -r -3 offrance@openfoodfrance.org:/home/offrance/apps/openfoodnetwork/shared/assets/ openfoodnetwork@prod.openfoodfrance.org:/home/openfoodnetwork/apps/openfoodnetwork/shared/assets/
```