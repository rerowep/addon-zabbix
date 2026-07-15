# Changelog

All notable changes to this template are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Zabbix Low-Level Discovery (LLD) for hosts, VMs, datastores, virtual
  networks, clusters, users, and groups, with per-resource items and
  triggers created automatically instead of only cluster-wide aggregates.
- Per-VM monitoring: state, LCM state (with FAILED/UNKNOWN triggers),
  allocated CPU, and allocated memory.
- Per-VM real (hypervisor-reported) CPU/memory usage as a percentage of
  each VM's own allocation, sourced from a new per-VM `onevm show -x`
  fetch (`one.vm.raw[{#VMID}]`), with WARNING/HIGH triggers on CPU
  (reusing `{$CPU.REAL_UTIL.WARN}`/`{$CPU.REAL_UTIL.CRIT}`) and a
  WARNING trigger on memory exceeding its own allocation (new
  `{$MEMORY.REAL_UTIL.VM.WARN}` macro, default 100 — over 100% means
  the VM is running on hot-add/ballooning headroom, not just "high
  usage," so it doesn't reuse the host-level 80/90 tiers).
- Per-group VM aggregates on the group discovery rule: allocated
  CPU/memory (summed from the bulk VM pool), average real CPU/memory
  usage % (via a `CALCULATED` item using `avg_foreach()` with a tag
  filter), and a problem VM count (FAILED/UNKNOWN LCM state) — lets the
  dashboard scale to large VM counts by showing one tile/line per
  OpenNebula group instead of per VM. The tag filter needs a
  synthesized `{#GROUPTAG}` macro (`"one_group:" + NAME`, built in the
  group discovery rule's `JavaScript` preprocessing) since Zabbix's
  calculated-formula grammar doesn't allow a literal prefix
  concatenated with a macro directly in a `?[tag=...]` condition.
- Per-cluster monitoring: host/VM counts and CPU/RAM/datastore/network
  pressure, scoped via OpenNebula's cluster pool data.
- User and group quota monitoring (VM count, CPU, and memory quota usage
  percentage), fetched via `oneuser show -x`/`onegroup show -x`.
- Real, hypervisor-reported CPU/RAM usage (as opposed to OpenNebula's
  allocated/overcommittable capacity), sourced from `onehost show -x`'s
  `MONITORING/CAPACITY` block, both per-host and as a fleet-wide
  aggregate via `CALCULATED` items using `foreach()`.
- Template macros for every WARNING/HIGH trigger threshold (CPU, memory,
  real CPU/memory, disk free %, network free %, quota %), tunable from
  Templates → Macros without editing trigger expressions.
- `component` tag (`cpu`, `memory`, `storage`, `network`, `host`, `vm`,
  `cluster`, `quota`, `inventory`, `raw`) and `software: opennebula` tag
  on every item and trigger.
- Four-page dashboard:
  - **Overview** — Problems widget, CPU/RAM/Disk gauges paired with
    history graphs, and pie charts for hosts/VMs/VNet leases/VM LCM
    health.
  - **Host/Cluster** — SVG graph widgets with wildcard item patterns
    covering every discovered host, datastore, network, and cluster.
  - **VMs** — a per-group summary (Honeycomb widgets for CPU/memory
    allocated and problem VM count, SVG graphs for average real
    CPU/memory usage %) stacked above the per-VM detail (Honeycomb
    widgets for CPU, RAM, and status, plus SVG graphs for real
    CPU/memory usage %).
  - **VM Detail** — an Item navigator + Graph widget pair (one for
    CPU, one for memory) letting you pick a single VM and see its
    history, using Zabbix 7.0's widget broadcasting and a new `vm` tag
    (grouping each VM's items together in the navigator).
- Value maps for OpenNebula host state and VM state so Latest Data and
  dashboards show names (`MONITORED`, `ACTIVE`, ...) instead of raw
  integers.
- `CHANGELOG.md` and `.markdownlint.json`.

### Changed

- Replaced the `one.sh` polling script and its tempfile-based data
  collection with Zabbix dependent items and XML XPath preprocessing:
  the agent now fetches raw XML once per resource type
  (`one.raw[host|vm|datastore|vnet|cluster|user|group]`) and Zabbix
  parses it directly, natively supporting history/trends per metric.
- Renamed "CPU/RAM Used %" to "CPU/RAM Allocated %" throughout items,
  triggers, graphs, and dashboard widgets, to distinguish OpenNebula's
  allocated (potentially overcommitted) capacity from real
  hypervisor-reported usage.
- Converted the absolute-value "CPU Usage", "RAM Usage", and "Disk
  Usage" line graphs into gauge widgets on the Overview page, paired
  with their existing "CPU %"/"RAM %"/"Disk %" history graphs.
- Merged the per-host "Allocated %" and "Real %" graphs (CPU and RAM)
  into single two-dataset SVG graphs instead of separate widgets.
- `onetemplates` UserParameter key renamed to `onetemplate` (matching
  every other OpenNebula CLI binary name).

### Removed

- `one.sh` and its tempfile-based data collection.
- The "CPU/RAM Used" absolute items, which queried `USED_CPU`/`USED_MEM`
  fields that don't exist in OpenNebula 7's `HOST_SHARE` schema and
  always returned 0.

### Fixed

- `--extended` was being passed to `onedatastore list`, which doesn't
  support that flag; it's now applied only to `onehost`/`onevm`/`onevnet`.
- A missing space in the UserParameter command (`--extended2>`) broke
  flag parsing.
- Host RAM fields (`TOTAL_MEM`, `MEM_USAGE`) are in KB, not MB; the unit
  conversion was corrected accordingly.
- An XPath predicate (`not(PARENT_NETWORK_ID)`) incorrectly excluded all
  virtual networks, since OpenNebula always emits an empty
  `<PARENT_NETWORK_ID/>` tag; corrected to
  `not(PARENT_NETWORK_ID/text())`.
