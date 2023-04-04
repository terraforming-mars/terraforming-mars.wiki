## Broken purges

It's not clear why some games are only partially purged in Postgres. A query that helps find those games is the following.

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