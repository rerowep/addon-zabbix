# OpenNebula Zabbix Template

Zabbix template for monitoring OpenNebula cloud.

## Description

Template includes preconfigured parameters, graphics and triggers for
complex monitoring OpenNebula cloud.

**Example dashboard:**

![OpenNebula template dashboard overview example](images/dashboard_overview.png)
![OpenNebula template host/cluster overview example](images/dashboard_host-cluster.png)
![OpenNebula template VMs overview example](images/dashboard_vms.png)

**Example triggers:**

![Zabbix triggers example](images/triggers.png)

<!-- TODO: images/dashboard.png needs to be captured from a live Zabbix
instance with this template imported (Monitoring --> Dashboards --> Open
Nebula). The dashboard has four pages: "Overview" (Problems widget,
gauges paired with classic graphs for the cluster-wide aggregates, and
pie charts for VNet leases/hosts/VMs/VM LCM health), "Host/Cluster" (SVG
graph widgets with wildcard item patterns for the LLD-discovered
per-host/datastore/network/cluster data), "VMs" (a per-group summary
plus the full per-VM detail, both via Honeycomb/SVG graph widgets), and
"VM Detail" (an Item navigator + Graph widget pair, letting you pick one
VM and see its CPU/memory history). A single screenshot of the Overview
page is probably enough; mention the other pages in the caption rather
than adding more images, unless you want all of them. graphs.png/
triggers.png should also be refreshed to match the current trigger
names, severities, and thresholds shown in this template. -->

## Development

To contribute bug patches or new features, you can use the github Pull
Request model. It is assumed that code and documentation are contributed
under the Apache License 2.0.

More info:

* [How to Contribute](http://opennebula.org/addons/contribute/)
* Support: [OpenNebula user forum](https://forum.opennebula.org/c/support)
* Development: [OpenNebula developers forum](https://forum.opennebula.org/c/development)
* Issues Tracking: [Github issues](https://github.com/OpenNebula/addon-zabbix/issues)

## Author

* [kvaps](mailto:kvapss@gmail.com)

## Compatibility

This add-on is compatible with OpenNebula 7.0+ (tested against 7.0.2) and
Zabbix 7.0+.

The template relies on Zabbix 7.0 dependent items and XML XPath
preprocessing, and on OpenNebula 7's `HOST_SHARE` monitoring schema
(`CPU_USAGE`/`MEM_USAGE`/`TOTAL_CPU`/`TOTAL_MEM`). For older
OpenNebula/Zabbix releases, use an earlier tag of this repository.

Note there's no separate "CPU/RAM Used" metric alongside "Allocated" —
`HOST_SHARE` only exposes `CPU_USAGE`/`MEM_USAGE` (what running VMs have
allocated on that host) and `TOTAL_CPU`/`TOTAL_MEM`, no distinct
"actual hardware utilization" field. `USED_CPU`/`USED_MEM` fields don't
exist in this schema, so real hypervisor usage (see below) is fetched
from `onehost show`'s `MONITORING/CAPACITY` block instead.

## Requirements

### OpenNebula Front-end Server

* Installed and configured `zabbix-agent`.

No other packages are required — the agent shells out directly to the
OpenNebula CLI (`onehost`, `onevm`, `onedatastore`, `onevnet`, `onecluster`,
`oneuser`, `onegroup`, `onetemplate`) and Zabbix itself parses the
resulting XML via its built-in XPath preprocessing, so `xmlstarlet` is no
longer needed.

## Limitations

Cluster-wide aggregate values (all hosts/VMs/datastores/networks combined)
are gathered by default. Per-resource monitoring is available through
Low-Level Discovery — see
[Discovery Rules](#discovery-rules--per-resource-monitoring) below.

## Installation

For install or update agent configuration on OpenNebula server execute:

```bash
curl -o /etc/zabbix/zabbix_agentd.d/opennebula_zabbix.conf https://raw.githubusercontent.com/opennebula/addon-zabbix/master/opennebula_zabbix.conf
systemctl restart zabbix-agent
```

Also the authentification file is required, you can use oneadmin account here:

```bash
mkdir -p /var/lib/zabbix/.one/
cp /var/lib/one/.one/one_auth /var/lib/zabbix/.one/one_auth
chown -R zabbix:zabbix /var/lib/zabbix
```

You can check agent configuration. Just run this command on Zabbix server:

```bash
zabbix_get -s <your_server> -k one.raw[host]
```

* If you see OpenNebula's `<HOST_POOL>...</HOST_POOL>` XML - everything is
  fine.
* If you see nothing or an error - check that the `zabbix` user has
  permission to run `onehost`/`onevm`/`onedatastore`/`onevnet` (the
  `/var/lib/zabbix/.one/one_auth` file from the previous step).

Download and improt zabbix template:

* **[zbx_template_opennebula.xml](https://github.com/opennebula/addon-zabbix/raw/master/zbx_template_opennebula.xml)**

## Configuration

### Configuring Zabbix-Server

By default items are computed cluster-wide (aggregated over every
datastore/network/host/VM). Each of these items is a **dependent item** on
one of the four raw XML items (`one.raw[host]`, `one.raw[vm]`,
`one.raw[datastore]`, `one.raw[vnet]`), with the actual computation
expressed as an XPath 1.0 expression in the item's preprocessing step. To
target a specific resource instead of the whole cluster, edit that
expression.

**For example:**

Go to the Templates --> Template OpenNebula --> Items, open `OpenNebula:
Datastore Free Space %` (key `one.datastore.pfree_space`) -->
Preprocessing, and add an `ID=101` predicate to scope it to one datastore:

```text
sum(//DATASTORE_POOL/DATASTORE/FREE_MB)
  div sum(//DATASTORE_POOL/DATASTORE/TOTAL_MB) * 100
-->
sum(//DATASTORE_POOL/DATASTORE[ID=101]/FREE_MB)
  div sum(//DATASTORE_POOL/DATASTORE[ID=101]/TOTAL_MB) * 100
```

  *where `101` - datastore id*

Similarly, for a specific network's free leases (item
`one.vnet.pfree_leases`):

```text
(sum(//VNET_POOL/VNET[not(PARENT_NETWORK_ID/text())]/AR_POOL/AR/SIZE) - sum(//VNET_POOL/VNET[not(PARENT_NETWORK_ID/text())]/USED_LEASES))
  div sum(//VNET_POOL/VNET[not(PARENT_NETWORK_ID/text())]/AR_POOL/AR/SIZE) * 100
-->
(sum(//VNET_POOL/VNET[ID=23]/AR_POOL/AR/SIZE) - sum(//VNET_POOL/VNET[ID=23]/USED_LEASES))
  div sum(//VNET_POOL/VNET[ID=23]/AR_POOL/AR/SIZE) * 100
```

  *where `23` - network id*

If you want to monitor multiple individual resources, clone the dependent
item (same master item, narrower XPath) and add separate triggers per
clone.

## Usage

You need to attach template to your OpenNebula host in Zabbix server.
After that you will have custom metrics and graphics.

## Discovery Rules & Per-resource monitoring

Beyond the cluster-wide aggregates, the template discovers each
individual resource via Zabbix Low-Level Discovery (LLD) and creates
per-resource items/triggers automatically:

* **Host discovery** (`one.host.discovery`) — per-host CPU/RAM
  allocated % and real (hypervisor-reported) used % (with the same
  WARNING/HIGH tiers as the cluster-wide items), running VM count, and
  host state (triggers if a specific host goes into ERROR).
* **VM discovery** (`one.vm.discovery`) — per-VM state, LCM state
  (triggers on FAILED/UNKNOWN), allocated CPU and memory, plus real
  (hypervisor-reported) CPU/memory usage as a percentage of that VM's
  own allocation, with WARNING/HIGH triggers (`{$CPU.REAL_UTIL.WARN}`/
  `{$CPU.REAL_UTIL.CRIT}` for CPU; a single WARNING at
  `{$MEMORY.REAL_UTIL.VM.WARN}`, default 100, for memory — over 100%
  specifically means the VM is running on hot-add/ballooning headroom
  beyond its base allocation, not just "high usage," so it gets its own
  dedicated macro rather than reusing the host-level 80/90 tiers). Like
  the quota discovery, the real usage percentages need one extra
  OpenNebula CLI call per discovered VM (`onevm show -x <id>`), since
  `MONITORING` is empty in the bulk pool listing — for clusters with
  many VMs this adds proportionally more load than the other discovery
  rules. The two real-usage items also carry a `one_group` tag (the
  VM's OpenNebula group name) so the group discovery below can
  aggregate them per group.
* **Datastore discovery** (`one.datastore.discovery`) — per-datastore
  free/used space (% and bytes), with the same WARNING/HIGH tiers.
* **VNet discovery** (`one.vnet.discovery`) — per-network free/used
  leases (% and absolute), with the same WARNING/HIGH tiers.
* **Cluster discovery** (`one.cluster.discovery`, from `onecluster list
  -x`) — per-cluster host/VM counts and CPU/RAM/datastore/network
  pressure, scoped via the `CLUSTER_ID`/`CLUSTER_IDS`/`CLUSTERS` fields
  each pool already carries.
* **User & Group quota discovery** (`one.user.discovery` /
  `one.group.discovery`) — VM/CPU/memory quota usage per user and group,
  with a WARNING trigger at >90% of quota. Unlike the other discovery
  rules, these issue one extra OpenNebula CLI call per discovered
  user/group (`oneuser show -x <id>` / `onegroup show -x <id>`), since
  quota data isn't included in the bulk pool listing that would
  otherwise back a single shared dependent item — for clusters with many
  users/groups this adds proportionally more load than the other
  discovery rules. Quota values of `-2` (unlimited) or `-1` (inherit
  group default) are excluded from the percentage check rather than
  producing a nonsensical result. An empty `VM_QUOTA` (no explicit quota
  set) parses cleanly to 0/0, so no false-positive trigger fires in that
  case. The group discovery rule also carries per-group VM aggregates —
  allocated CPU/memory (summed straight from the bulk VM pool, filtered
  by `GNAME`), average real CPU/memory usage % (via a `CALCULATED` item
  using `avg_foreach()` filtered by the `one_group` tag from VM
  discovery — see [Tagging](#tagging) for why this needs a synthesized
  `{#GROUPTAG}` macro rather than a plain string), and a problem VM
  count (same FAILED/UNKNOWN LCM codes as the fleet-wide "VMs
  Failed"/"VMs Unknown" items, filtered by `GNAME`) — see
  [Dashboard](#dashboard) below for why.

All discovery rules use the same mechanism: a `DEPENDENT` discovery rule
on the relevant raw XML item, with `XML to JSON` + a short `JavaScript`
preprocessing step (to normalize Zabbix's XML→JSON conversion, which
collapses a single-member pool to a bare object instead of a one-element
array) producing the LLD data, and `LLD macro paths` mapping `$.ID`/
`$.NAME` to `{#…ID}`/`{#…NAME}`. Item prototypes then extract their value
via their own `XML XPath` preprocessing step, scoped to the discovered ID.

Host and VM state items use Zabbix value maps (`OpenNebula host state`,
`OpenNebula VM state`) so Latest Data shows `MONITORED`/`ACTIVE`/etc.
instead of a raw integer. VM `LCM_STATE` intentionally has no value map —
OpenNebula has 60+ sub-states and only a handful were confirmed precisely
enough to label with confidence; the FAILED/UNKNOWN triggers already
name the condition in plain text instead.

## Dashboard

The template ships an "Open Nebula" dashboard with four pages:

* **Overview page** — a Problems widget, then paired rows: CPU
  Allocated % (gauge) \| CPU % (history), RAM Allocated % (gauge) \| RAM
  % (history), Disk Used % (gauge) \| Disk % (history), Hosts \| Hosts by
  State (pie), VMs \| VMs by State (pie), VNet Leases \| VNet Leases
  (pie), and Users \| VMs by LCM Health (pie). The gauges are a quick
  "how full right now" glance at fleet-wide usage — the same value shown
  as a history line in "CPU %"/"RAM %"/"Disk %", just as an at-a-glance
  dial instead of a time series (Zabbix's classic graphs can't gauge,
  which is why a dedicated gauge widget is used for this instead of a
  plain absolute-value line graph). Note the gauges' color bands are
  hardcoded to 80/90 (matching the
  `{$CPU.UTIL.WARN}`/`{$CPU.UTIL.CRIT}` macro defaults) rather than
  referencing the macros directly — Zabbix validates gauge threshold
  values as strict numbers, not macro placeholders, so if you tune those
  macros the gauge's visual bands need updating separately; the trigger
  itself still honors the macro. The "VMs by State" pie intentionally
  only covers the primary, mutually-exclusive states
  (Active/Pending/Poweroff/Suspended/Undeployed) — Failed/Unknown are
  excluded since they're LCM sub-states that can overlap with a VM's
  primary state, which would double-count it across slices; those two
  get their own "VMs by LCM Health" pie instead (Normal/Failed/Unknown),
  backed by a small `CALCULATED` item (`one.vms[normal]`) that exists
  purely to give that pie a "Normal" slice. Same reasoning applies to
  "Hosts by State", which only covers
  Monitored/Update/Disabled/Error/Offline. The "CPU %"/"RAM %" graphs
  each carry two lines — allocated and real (hypervisor-reported) usage,
  fleet-wide — instead of living in separate graphs, since they're two
  views of the same underlying resource.
* **Host/Cluster page** — modern SVG graph widgets using wildcard data
  set patterns (e.g. `Host *: CPU Allocated %`) so every discovered
  host/datastore/network/cluster shows up as its own line automatically,
  without editing the dashboard when new resources appear. Classic
  graphs can't do this — they require explicitly listing each item —
  which is why per-entity data uses the newer widget type while the
  cluster-wide aggregates keep using classic graphs (matching what
  Zabbix's own official templates still do for simple aggregates).
  "Per-Host CPU Allocated %" and "Per-Host RAM Allocated %" each carry
  two data sets — allocated and real (hypervisor-reported) usage per
  host — same reasoning as the Overview page's merged "CPU %"/"RAM %"
  graphs.
* **VMs page** — a per-group summary on top, then the full per-VM
  detail below. Zabbix's dashboard widgets have no notion of nesting
  or grouping within themselves (a Honeycomb is either "one tile per
  VM" or "one aggregated tile per group," never "VMs clustered under
  their group in one widget"), so the two views are stacked as
  separate sections rather than merged:
  * **Group summary** (top) — three full-width Honeycomb widgets
    (Group CPU Allocated, Group Memory Allocated, Group Problem VMs),
    then "Group Avg Real CPU %"/"Group Avg Real Memory %" SVG graphs —
    one tile/line per group. The "Problem VMs" honeycomb (green at 0,
    red at 1+) is a count rather than a single status, since a group
    of VMs can't collapse to one clean ACTIVE/FAILED color the way a
    single VM can. "Allocated" tiles sum each group's VM CPU/memory
    allocations directly from the bulk VM pool; "Avg Real %" graphs
    average each group's VMs' real (hypervisor-reported) usage — see
    the group discovery bullet above for how the aggregation works.
  * **Per-VM detail** (below) — the original three Honeycomb widgets
    (Per-VM CPU, Per-VM RAM, Per-VM Status) plus "VM Real CPU %"/"VM
    Real Memory %" SVG graphs, one tile/line per VM. This is the same
    content the group summary can't show individually — drill from
    "Group X's avg CPU looks high" in the summary down to "which VM in
    Group X" here (or in Latest Data, filtered by the `one_group` tag).
    On a cluster with a very large VM count this section is the one
    that gets crowded again; the group summary above it is what stays
    readable regardless of fleet size.
  Honeycomb, not Top Hosts/Top Items, is the widget used for both
  sections (see below for why): each tile is one discovered
  entity (group or VM), labeled with its name (extracted from the item
  name via `regsub`).
* **VM Detail page** — pick one VM and see its history, using Zabbix
  7.0's **Item navigator** + **Graph** widget pairing (widget
  "broadcasting"): the Item navigator lists CPU-related items (`VM *:
  CPU`, `VM *: Real CPU %`) grouped by a `vm` tag (so both metrics for
  the same VM nest under one entry you can expand), and the Graph
  widget next to it renders whatever item you click via
  `ds.0.itemids.0._reference`. A second navigator/graph pair below does
  the same for memory (`VM *: Memory`, `VM *: Real Memory %`). This is
  two separate pairs, not one — Zabbix's broadcast is "the graph shows
  whatever was last clicked in its paired navigator," so a single pair
  can't show CPU and memory at once; clicking a VM in both navigators
  gets you both graphs side by side for that VM.

Not included: a "Top Hosts"/"Top Items" ranked table. Top Hosts ranks
**real Zabbix hosts** against each other; in a template dashboard the
host/group filter is removed entirely and it resolves to "the one host
this template is attached to," so it can't rank our LLD-discovered
compute nodes (which are items on that single host, not separate
Zabbix hosts). Top Items ranks by *item* rather than by host, which
would fit here — confirmed against Zabbix's own Proxmox VE template,
which uses it exactly this way for per-VM metrics on a single host —
but Top Items itself only exists from **Zabbix 7.4 onward** (verified
against Zabbix's `release/7.0` vs `release/7.4` branches: the widget
directory simply isn't present in 7.0), and this template's floor is
7.0. Using it would show "No permissions to referred object or it does
not exist!" on 7.0/7.2 instances, since the frontend doesn't recognize
the widget type at all. Honeycomb is the widget used instead — it
supports wildcard item patterns (including in template dashboards),
one tile per matching item, which is exactly the LLD shape here. The
trade-off is that each Honeycomb tile can only show one primary value,
so CPU/Memory/Problem-count need three separate widgets rather than
one combined table row.

## Tagging

Items are tagged with a `component` tag (`cpu`, `memory`, `storage`,
`network`, `host`, `vm`, `cluster`, `quota`, `inventory`, or `raw` for the
XML-fetching master items) instead of a single blanket tag, so you can
filter Problems/Latest data by component across the whole template —
matching the convention used in Zabbix's own official templates.

The two per-VM real-usage items (`one.vm.real_pused_cpu[{#VMID}]`/
`one.vm.real_pused_mem[{#VMID}]`) additionally carry a `one_group` tag
set to the VM's OpenNebula group name. This isn't part of the
`component` convention above — it exists so the per-group `CALCULATED`
items on the VMs dashboard page can aggregate across a group's VMs via
`avg_foreach()`'s tag filter, since Zabbix's aggregate functions can't
otherwise select "every VM owned by group X" out of a flat set of
per-VM items.

That filter can't be written as `?[tag="one_group:{#GROUPNAME}"]`,
even though that's exactly the string Zabbix needs to match — Zabbix's
calculated-formula grammar only allows the tag condition's value to be
a literal quoted string *or* a bare LLD macro, never a literal prefix
concatenated with a macro. So the group discovery rule's `JavaScript`
preprocessing step synthesizes a second LLD field, `GROUPTAG`
(`"one_group:" + NAME`), mapped to its own `{#GROUPTAG}` macro; the
aggregate items then use the valid bare-macro form
`?[tag={#GROUPTAG}]`, which resolves at discovery time to e.g.
`one_group:web` — Zabbix's tag matching splits that on the colon into
name/value itself, so it still matches the plain `one_group` tag on
the VM items.

One more grammar quirk: `avg_foreach()` (like every `_foreach()`
function) can't stand alone as a calculated item's whole formula — it
must be the sole argument of an outer math function such as `avg()`,
`sum()`, or `count()`. So the params are `avg(avg_foreach(...))`, not
`avg_foreach(...)` directly; the outer `avg()` looks redundant (it's
averaging a single already-averaged number) but is mandatory syntax,
the same pattern the fleet-wide real-usage items already use
(`sum(last_foreach(...))`).

Separately, the four per-VM CPU/memory items (`one.vm.cpu[{#VMID}]`,
`one.vm.memory[{#VMID}]`, `one.vm.real_pused_cpu[{#VMID}]`,
`one.vm.real_pused_mem[{#VMID}]`) carry a `vm` tag set to the VM's name
— not to be confused with the `component: vm` tag on state/LCM state
items, since "vm" is being used as a tag *name* here, not a `component`
*value*. This is what lets the VM Detail page's Item navigator widgets
group a VM's CPU/memory items together under one entry (via
`group_by.0.tag_name: vm`), mirroring the same pattern used by
Zabbix's own Proxmox VE template to group per-VM metrics.

## Trigger Thresholds

All WARNING/HIGH thresholds are template macros, not hardcoded numbers, so
you can tune them per-deployment from Templates → OpenNebula → Macros
without touching any trigger expression or XPath:

| Macro | Default | Applies to |
| --- | --- | --- |
| `{$CPU.UTIL.WARN}` | 80 | Host/cluster/fleet CPU allocated % |
| `{$CPU.UTIL.CRIT}` | 90 | Host/cluster/fleet CPU allocated % |
| `{$MEMORY.UTIL.WARN}` | 80 | Host/cluster/fleet memory allocated % |
| `{$MEMORY.UTIL.CRIT}` | 90 | Host/cluster/fleet memory allocated % |
| `{$CPU.REAL_UTIL.WARN}` | 80 | Host/fleet/VM real (hypervisor) CPU used % |
| `{$CPU.REAL_UTIL.CRIT}` | 90 | Host/fleet/VM real (hypervisor) CPU used % |
| `{$MEMORY.REAL_UTIL.WARN}` | 80 | Host/fleet real (hypervisor) memory used % |
| `{$MEMORY.REAL_UTIL.CRIT}` | 90 | Host/fleet real (hypervisor) memory used % |
| `{$MEMORY.REAL_UTIL.VM.WARN}` | 100 | Per-VM real memory % vs allocation |
| `{$DISK.PFREE.WARN}` | 20 | Datastore/cluster/fleet free space % |
| `{$DISK.PFREE.CRIT}` | 10 | Datastore/cluster/fleet free space % |
| `{$NETWORK.PFREE.WARN}` | 20 | Network/cluster/fleet free leases % |
| `{$NETWORK.PFREE.CRIT}` | 10 | Network/cluster/fleet free leases % |
| `{$QUOTA.PUSED.WARN}` | 90 | User/group VM/CPU/memory quota % |

Every item and trigger also has a `description` explaining what it
measures and, for triggers, which macro tunes it — visible from the
Zabbix UI without needing this README open.

## Tuning & Extending

All per-resource metrics are dependent items on one of the raw XML items
(`one.raw[host]`, `one.raw[vm]`, `one.raw[datastore]`, `one.raw[vnet]`,
`one.raw[cluster]`, `one.raw[user]`, `one.raw[group]`, plus the
per-entity `one.host.raw[{#HOSTID}]`/`one.vm.raw[{#VMID}]` for real
hypervisor usage and `one.user.raw[{#USERID}]`/`one.group.raw[{#GROUPID}]`
for quotas) — open an item's Preprocessing tab in the Zabbix UI to see or
change its XPath expression. To add a new metric, add a dependent item on
the relevant raw item with an `XML XPath` preprocessing step; you don't
need to touch `opennebula_zabbix.conf` unless you need a field
OpenNebula's CLI doesn't already return in `-x`/`--extended` output.
