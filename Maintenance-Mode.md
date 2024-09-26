## The Server is Down for Maintenance

**The Terraforming Mars web app is down for its first maintenance in four years. It is expected to start around 10PM ET (0200 GMT)**

It is not clear how long it will last.

In the meantime, there's

http://tfm-community.herokuapp.com
https://terraforming-mars-chemical-2d3ec2e9d334.herokuapp.com/

## The technical details

In order to reduce database consumption, the app is undergoing a lot of storage efficiency improvements. This most recent one is deleting hundreds of thousands of rows of data. However, that itself doesn't resolve the storage issue because now the database takes up the same out of disk space, but now has these holes that are just considered unused. In order to actually realize the storage benefits, the database has to undergo a `VACUUM FULL` operation, which will reorder the database so it is nice and compact. If you're familiar with how disks used to be defragged, it's like that.

`VACUUM FULL` is a powerful Postgres operation, but it also maintains exclusive access to the database, which means nothing else can read or write to the database while the full vacuum is in progress.

Some `VACUUM` operations have taken 45 minutes to an hour. This could take longer. It's the first time I've run `VACUUM FULL`.

Once it is back up and running, if things go as expected, we can start to restore longer games like we used to have.
