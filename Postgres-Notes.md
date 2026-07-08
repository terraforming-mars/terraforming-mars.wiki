## Vacuum

Vacuum is supposed to reclaim space, but it doesn't seem to be terribly efficient. I mean, it works, but it doesn't
seem to release enough to provide reasonable efficient row counts.

Some notes:

* https://dba.stackexchange.com/questions/35814/how-to-view-the-current-settings-of-autovacuum-in-postgres shows great information about autovacuum settings.

* https://devcenter.heroku.com/articles/managing-vacuum-on-heroku-postgres

### Full Vacuum

A full vaccuum is supposed to do a lot more, but you should put the server in maintenance mode first. For Heroku, this is described at https://devcenter.heroku.com/articles/maintenance-mode . Be sure to have a clear maintenance URL.  The main one is, https://docs.google.com/document/d/1GyUSXgrQ0ScerP361WfY47DRy-rHtyCEo4XHTCDzRoc/pub, but you should use another one.

Steps:

1. Announce that it's set into maintenance mode for a short while. It's up to you how much notice to give.
2. `heroku maintenance:on`
3. Go to the web app and see the maintenance page.
4. `heroku psql`
5. `vacuum full;`
6. `heroku maintenance:off`
7. Go to the web app and see the app.
8. Announce that the server is back
9. Check how much the vaccuum did.

## More notes:

* You can monitor the process of the full vacuum with this command: `SELECT phase, heap_tuples_scanned, heap_tuples_written, index_rebuild_count FROM pg_stat_progress_cluster;`

## More on Row Counts

* https://stackoverflow.com/questions/7943233/fast-way-to-discover-the-row-count-of-a-table-in-postgresql
* https://wiki.postgresql.org/wiki/Count_estimate
