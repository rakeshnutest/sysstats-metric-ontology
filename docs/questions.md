# Questions to ask the sysstat ontology

Ask these against the Panacea semantic layer. The expected row is a minute
from `panacea.nu_metrics_sysstats_1min_mv`, not a narrative from
`nu_ai_reports`.

For every question, the query must:

- filter `metric_name` to the id in the table below
- filter `log_bundle_id` to the bundle in the question
- group by `ts_bucket`, `cvm_ip`, `component_instance`
- read the value with `maxMerge(max_v)` or `avgMerge(avg_v)`

A value above 0 is the minute that condition was seen. Swap `1910` for the
bundle under investigation.

| Question | metric_name |
|---|---|
| When was TX dropout seen for bundle 1910? | `host_nic_tx_dropped` |
| When were host NIC receive drops seen for bundle 1910? | `host_nic_rx_dropped` |
| When did host NIC CRC errors occur for bundle 1910? | `host_nic_rx_crc_errors` |
| When were host NIC transmit errors seen for bundle 1910? | `host_nic_tx_errors` |
| When did ethtool report TX drops for bundle 1910? | `ethtool_tx_dropped` |
| When did ethtool report RX CRC errors for bundle 1910? | `ethtool_rx_crc_errors` |
| What was the SAR TX drop rate for bundle 1910? | `sar_tx_drops_per_sec` |
| What was the SAR RX drop rate for bundle 1910? | `sar_rx_drops_per_sec` |
| What was the SAR receive packet rate for bundle 1910? | `sar_rx_packets_per_sec` |
| What was the SAR interface utilization for bundle 1910? | `sar_ifutil_pct` |
| What was the maximum Cassandra GC pause for bundle 1910? | `CASSANDRA_GC_max_pause_time_ms` |
| What was the total Cassandra GC pause time for bundle 1910? | `CASSANDRA_GC_total_pause_time_ms` |
| When did Cassandra admission control drop operations for bundle 1910? | `CASSANDRA_ADMCTL_drops_per_sec` |
| What was the Cassandra column-family read rate for bundle 1910? | `CASSANDRA_CF_reads_per_sec` |
| How much Stargate cache was allocated for bundle 1910? | `stargate_cache_allocated_memory` |
| How busy was the host CPU for bundle 1910? | `host_cpu_busy_percent` |
| What was the nice CPU percent for bundle 1910? | `cpu_gnice_percent` |
| How much disk was free for bundle 1910? | `disk_available_gb` |
| What was the disk await time for bundle 1910? | `disk_avg_await_ms` |
| How much host memory was active for bundle 1910? | `meminfo_host_active` |
| What was the average ping latency for bundle 1910? | `ping_all_avg_latency` |
| What was the average TCP RTT for bundle 1910? | `tcp_socket_avg_rtt_ms` |
| How much oplog was dirty for bundle 1910? | `oplog_dirty_mb` |
| How many NFS clients were active for bundle 1910? | `nfs_active_clients` |
| What was the iotop disk read for bundle 1910? | `iotop_actual_disk_read` |
| How much memory did Curator use for bundle 1910? | `curator_memory_actual_used` |

## Template for any other loaded metric

"When was `<metric_name>` seen for bundle `<id>`?"

That form covers the other definitions loaded with this set (680 names:
the eligibility-profile dictionary plus the host NIC, ethtool, SAR, and
ping counters). The reply is wrong if it quotes `issue_summary` or never
mentions `metric_name`.

## CPU, memory, cgroup, disk, IO, and packets

Ask for the measurement and the bundle. The row is still a minute from
`nu_metrics_sysstats_1min_mv`.

| Question | metric_name |
|---|---|
| How busy was the CPU for bundle 1910? | `host_cpu_busy_percent` |
| What was the CPU iowait for bundle 1910? | `cpu_iowait_percent` |
| What was the load average for bundle 1910? | `top_load_avg_1min` |
| How much memory was used for bundle 1910? | `memory_usage_percent` |
| How much memory was free for bundle 1910? | `memory_free_gb` |
| Was there memory pressure for bundle 1910? | `psi_memory_some_avg60` |
| How much swap was used for bundle 1910? | `meminfo_host_swap_used` |
| What was the cgroup memory usage for bundle 1910? | `cgroup_memory_usage_percent` |
| What was the cgroup memory limit for bundle 1910? | `cgroup_memory_limit_bytes` |
| What was the cgroup RSS for bundle 1910? | `cgroup_rss_bytes` |
| How much disk was free for bundle 1910? | `disk_available_gb` |
| Was the disk full for bundle 1910? | `disk_usage_percent` |
| What was the disk await time for bundle 1910? | `disk_avg_await_ms` |
| What were the disk read IOPS for bundle 1910? | `disk_read_iops` |
| What were the disk write IOPS for bundle 1910? | `disk_write_iops` |
| What was the iotop disk read for bundle 1910? | `iotop_actual_disk_read` |
| Was there IO pressure for bundle 1910? | `psi_io_some_avg60` |
| How many packets were received for bundle 1910? | `host_nic_rx_packets` |
| How many packets were sent for bundle 1910? | `host_nic_tx_packets` |
| Were packets dropped for bundle 1910? | `host_nic_rx_dropped` |
| What was the SAR receive packet rate for bundle 1910? | `sar_rx_packets_per_sec` |

## Logs

Log questions read `panacea.nu_logs_local`. They do not read
`nu_ai_reports.issue_summary`. Every query filters `log_bundle_id` and
limits the rows. `event_time` is when the line was written, `component` is
the service, and `message` is the line.

| Question | definition |
|---|---|
| Show error logs for bundle 1910. | Error and fatal log lines |
| Show stargate logs for bundle 1910. | Stargate logs |
| Show cassandra errors for bundle 1910. | Cassandra logs |
| Show curator logs for bundle 1910. | Curator logs |
| What did logbay run for bundle 1910? | Logbay command output |

## Cause of a bundle

Do not answer a cause, an RCA, or a choke from `nu_ai_reports`. `issue_summary`
and `rca` are an AI write-up. Do not read
`nu_events_prism_proxy_anomaly_analysis_results` either.

The cause is the fatal sysstat line, with fatal and critical logs (`F` and
`C`) for the same CVM. A multi-bundle id is not `log_bundle_id`.

| Level | Where it applies | Line |
|---|---|---|
| Warning | cgroup memory, host CPU, memory, disk utilization | 60 percent |
| Critical | cgroup memory, host CPU, memory, disk utilization | 80 percent |
| Fatal | cgroup memory, host CPU, memory, disk utilization | 99 percent, including 100 |
| Warning | CPU iowait | 10 percent |
| Critical | CPU iowait | 20 percent |
| Warning | disk await | 10 ms |
| Critical | disk await | 20 ms |
| Fault | RX errors, TX errors, CRC errors, RX drops, TX drops | any value above zero |

| Question | definition |
|---|---|
| What is the RCA for bundle 1910? | RCA report |
| What choked the system for bundle 1910? | Correlated sysstat outlier hours |
| When was cgroup memory fatal for bundle 1910? | Cgroup memory fatal |
| When was cgroup memory at the warning line for bundle 1910? | Cgroup memory warning |
| When were TX errors seen for bundle 1910? | TX errors |
| When were RX drops seen for bundle 1910? | RX drops |
| Show fatal log timestamps for bundle 1910. | Fatal and critical log timestamps |
