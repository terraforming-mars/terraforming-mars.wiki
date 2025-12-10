## Broken purges

Some games are only partially purged in Postgres. It seems to be due to an active game where people take actions that save rows even though the underlying tables were purged.

A query that helps find those games is the following.

```
SELECT
  all_games.game_id
FROM
  (SELECT distinct game_id FROM games) AS all_games
LEFT JOIN
  (SELECT game_id FROM games WHERE save_id = 0) AS initial_rows
ON
  initial_rows.game_id = all_games.game_id
WHERE
  initial_rows.game_id IS NULL;
```

After which you can manually delete games with commands like

`DELETE FROM games where game_id='...';`
and
`DELETE FROM participants where game_id='...';`

Obviously those two commands can link up with the `SELECT` statement above if necessary.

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

## More on Row Counts

* https://stackoverflow.com/questions/7943233/fast-way-to-discover-the-row-count-of-a-table-in-postgresql
* https://wiki.postgresql.org/wiki/Count_estimate
