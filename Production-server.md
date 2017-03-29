The production server: configuration, backups, etc.

## Configuration
Is a *DigitalOcean* droplet

Configured with this process [this GoRails guide on setting up a Ruby on Rails production environment: 'Deploy Ruby On Rails on Ubuntu 14.04 Trusty Tahr'](https://gorails.com/deploy/ubuntu/14.04)

With these differences:
- no documentation is installed for any gems.  This is accomplished by setting the `--no-documentation` option for the `deploy` user as follows:
  - when you're logged in to the production server as the `deploy` user, execute this command: `echo "gem: --no-document" > ~/.gemrc`


### To log in as the deployment user, you must use **SSH**.
  This means you cannot use the DigitalOcean console to log in as that user.
  Please contact one of the project leads if you need the userid and SSH access.


### Environment Variables
Environment variables are used to set passwords, users, etc.  These are set in a `.env` file, and the `dotenv` is used to access them.  The Capistrano component `capistrano/env-config` uses (required) `dotenv`; that is how the `dotenv` gem is included in the project (how it gets into `Gemfile.lock`).



## Logs

### cron log
By default, Ubuntu does not log cron activity to a separate log.  This was changed by editing `\etc\rsyslog.d\50-default.conf` and removing the `#` to uncomment out the line before `cron.*`.  Then `rsyslog` the and `cron` services were restarted.

### Log rotation
The logs (the logs in the Rails /logs directory) are 'rotated' using the unix `logrotate` program.
This means that the logs are copied and compressed on a certain schedule so that we don't end up with 1 giant log file.

The log rotation schedule was set up as is described in this guide:
[GoRails guide 'Rotating Rails Production Logs with LogRotate'](https://gorails.com/guides/rotating-rails-production-logs-with-logrotate)

Except that we currently keep *all* logs.  Until we know how much data to keep and/or have another place to store the older logs, we will keep them all.

Before changing `/etc/logrotation.conf`, a copy of the file was saved as `/etc/logrotation.conf.orig`

## Backups

Backups were set up using the `backups` and `whenever` gems as is described in this [GoRails guide for setting up production backups: 'Hourly Production Server Database And File Backups'](https://gorails.com/guides/hourly-production-server-database-and-file-backups) ***EXCEPT*** backups are done _daily_ instead of hourly since the current use is not that heavy.

[Backup a Rails Database With the Backup and Whenever Gems](http://vladigleba.com/blog/2014/06/30/backup-a-rails-database-with-the-backup-and-whenever-gems/) is a blog post that describes setting up backups using the same approach.  This blog post describes how to set up the configuration for the `whenever` gem.


