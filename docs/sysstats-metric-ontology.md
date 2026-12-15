# Sysstat metric ontology

Learnings from wiring questions about Panacea ClickHouse metrics through a
local semantic layer. The 680 metric definitions themselves are rows in that
local store, attached to the term for `nu_metrics_sysstats_1min_mv`. This
note is what to remember when those questions come back wrong.

## Where a metric lives

`nu_metrics_sysstats` is about 103 billion rows and is not a table to scan
for an answer. The catalogued table is `panacea.nu_metrics_sysstats_1min_mv`.

| Column | How to read it |
|---|---|
| `metric_name` | The metric id, for example `host_nic_tx_dropped` |
| `log_bundle_id` | The bundle the question names |
| `ts_bucket` | UTC minute the value was observed |
| `cvm_ip`, `component_instance` | Which CVM and which NIC or device |
| `max_v`, `avg_v`, `min_v`, `cnt` | `AggregateFunction` columns. Read them with `maxMerge(max_v)`, `avgMerge(avg_v)`, `minMerge(min_v)`, and `countMerge(cnt)` |

TX dropout is `metric_name = 'host_nic_tx_dropped'`. A merged value above 0
in a minute is a transmit drop. Receive drops are `host_nic_rx_dropped`.
SAR's per-second counters are separate names, such as `sar_tx_drops_per_sec`.

Do not answer a metric question from `nu_ai_reports.issue_summary`. That
column is an incident write-up. For bundle 1910 it described a SQL Server
lease timeout during a storage latency spike, which is not a NIC TX drop.

## What was loaded

680 definitions, one per metric:

- 645 distinct `metric_name` values from `nu_metric_eligibility_profiles`
- 35 host NIC, ethtool, SAR, and ping counters the metric parsers emit that
  were missing from that dictionary, including `host_nic_tx_dropped`

Each definition tells the query to filter `metric_name`, restrict
`log_bundle_id` to the bundle in the question, group by `ts_bucket`,
`cvm_ip`, and `component_instance`, and read `maxMerge(max_v)`.

Names that exist only inside the raw 103-billion-row table, and that have
never been profiled and are not one of those parser counters, are not in
this set.

## Why answers went wrong

- The chat refuses every question until at least one Term with
  `source = 'semantic'` exists. A loaded catalog is not enough.
- A placeholder term whose description is only the table name is not found
  for "tx dropout". The definition has to name the metric.
- Schema search embeds the question before it writes SQL. If that embed
  call cannot connect, the reply is "Unable to retrieve schema due to
  connection errors" and ClickHouse is never queried.
- `ntnx-nemotron3-super` spends a long time reasoning before it returns
  text, so each table description or SQL step takes tens of seconds.
  `beam-1-501b` on the same enterprise gateway returns clean JSON in under
  a second. `perf-panaecia` is not accepted by that gateway key.

## Asking

Use the questions in `questions.md`. Replace the bundle id when the
question is about a different bundle. The answer should name the metric,
the minute (`ts_bucket`), the CVM, and the NIC or device. It should not be
a paragraph from `issue_summary`.

## Cause, warning, critical, and fatal

An RCA question is not answered from `nu_ai_reports.issue_summary` or
`nu_ai_reports.rca`, and not from the prism anomaly summary. Those are
write-ups.

Cgroup memory, host CPU, memory, and disk utilization use 60 percent as the
warning line, 80 percent as the critical line, and 99 percent as the fatal
line. CPU iowait uses 10 and 20 percent. Disk await uses 10 ms and 20 ms.
RX errors, TX errors, CRC errors, RX drops, and TX drops are faults at any
value above zero. Fatal and critical log lines are levels `F` and `C`.
