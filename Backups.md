Backups are also managed in S3. Do run through the [[file storage]] steps first, particularly the last bit about creating buckets specifically for the backups!

### Database

Automatic database backups are managed with the [db2fog](https://github.com/yob/db2fog) gem using the Amazon S3 configuration entered in the Spree Admin Configuration page under Image Settings.

### Files

Files should be stored on S3 directly.