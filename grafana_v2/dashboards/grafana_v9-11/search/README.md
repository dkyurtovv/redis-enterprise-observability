# Redis Search dashboards

## Search on Flex

[RediSearchFlex.json](RediSearchFlex.json) uses [RediSearchQPS.json](RediSearchQPS.json) as its base, removes its legacy **Memory** row, and appends one expanded row named **Flex** at the bottom. Only the dashboard title and UID change so the two dashboards can coexist. All remaining original panels and queries, row order, expansion states, selectors and defaults are preserved; the removed row’s gap is closed.

The template targets Grafana **11.6.5**, uses built-in panels and retains the original `${DS_PROMETHEUS}` data-source binding. Bind that placeholder to your Prometheus data-source UID when importing or provisioning, following the existing repository setup convention.

The Flex row has separate compact sections for Overall, VECTOR, TEXT, TAG, NUMERIC, GEO, document table and MISSING. Overall includes RAM and SST usage and separate average RAM/SST storage per index. RAM and SST storage use separate charts. TEXT and TAG include RAM metadata; NUMERIC and GEO have only memtable RAM and SST storage. Panel titles omit the surrounding section’s field type. Info tooltips explain Overall metrics, TEXT/TAG dictionaries, and total vector RAM. Each resource metric has its own graph, with one line per Redis process and an additive database total including replicas. Legends are simple colored lists identifying the database and Redis processes. Series are unstacked so the database total is not added to its constituent processes. Total vector RAM can include shared allocations absent from its components.

The new resource queries work with DMC's `redis` shard label and Neptune's `shard_id` label. They require `db`, Redis health and Search index-count metrics. Neptune must configure the database-name label. New resource totals include healthy shard processes, including primaries and replicas. Largest-index RAM and SST measurements use separate panels with a line for each Redis process, including replicas. They are maxima on one shard process and cannot identify the largest distributed index. These metrics expose sizes only, without the index names. Shared disk-cache usage can remain positive after indexes are dropped.

The Flex row supplies zero for omitted resource samples only while the shard reports both healthy Redis and the Search index-count baseline. Unavailable monitoring produces gaps or N/A. Totals cover reporting healthy shard processes, including replicas and can be incomplete during partial failures. This zero filling does not store additional Prometheus samples.

The original rows retain their existing query behavior, including legacy metric names and aggregations. Their compatibility with Neptune and the missing field-statistics exports remain separate follow-ups; this addition does not change those panels.

Run the [interactive preview](../../../search_flex_preview/README.md) to compare the preserved dashboard and exercise the new Flex row with mock data.

Average-per-index panels divide each Redis process’s usage by its own index count. The database line divides combined usage across primaries and replicas by the logical index count, counted once. It represents the average complete index footprint across reporting processes, rather than an average shard-local index copy. Both averages are N/A when no indexes exist.
