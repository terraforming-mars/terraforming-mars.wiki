# Prometheus Metrics & Stats Endpoints

The server exposes two read-only diagnostic endpoints, each gated by its own ID.

## Prometheus Metrics

`GET /api/metrics?serverId=<SERVER_ID>` is backed by the [`prom-client`](https://github.com/siimon/prom-client) library. It returns metrics in Prometheus text format for scraping by an external Prometheus instance.

See https://github.com/terraforming-mars/tfm-prometheus/ for instructions on how you can install your own for your own instance.

## Database Stats

`GET /api/stats?serverId=<STATS_ID>` returns a pretty-printed JSON dump of
database-level stats (`Database.getInstance().stats()`).

Despite reusing the same query parameter name (`serverId`), this is checked against a
separate `STATS_ID` environment variable, not `SERVER_ID`.

Neither check is meant as strong security — it's just enough to keep these endpoints from
being hit by anyone who stumbles on the URL.