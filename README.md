# hopper_monitor

Automated GPU/CPU/queue utilization tracker for `hopper.cluster`, updated every 30 minutes by cron. Usernames are anonymized to a stable per-account pseudonym; lab names are real.

Last updated: 2026-12-27T23:30:09-08:00
Samples: 6900 queue snapshots total (336 in the last 7 days), 6639 GPU snapshots total (335 in the last 7 days)

## Resources

`hopper.cluster` currently reports **60 GPUs** and **2176 CPUs** total:

| Nodes | Count | CPUs/node | RAM/node | GPUs/node |
|---|---:|---:|---:|---|
| `gpu01`-`gpu15` | 15 | 128 | 750 GB | 4× NVIDIA L40S (48 GB VRAM) |
| `himem01`-`himem02` | 2 | 128 | 3000 GB | none |

## Headline

- **0.0%** (last 7 days) vs **50.7%** (all time) of the cluster's 60 GPUs allocated, averaged across samples
- **89.1%** (last 7 days) vs **66.6%** (all time) average observed `nvidia-smi` utilization *when* a GPU is allocated to a job
- **48.9%** (last 7 days) vs **81.7%** (all time) average cgroup CPU utilization *when* a CPU is allocated to a job

## Most open times

Based on 145 days of history so far, `hopper.cluster` has historically been most open on **Sundays** (45.8% of GPUs allocated on average) and around **08:00-09:00** (48.0% of GPUs allocated on average). Recomputed from all-time data on every cron tick, so it sharpens as more history accumulates.

## Per lab / per user

<table>
<tr><th>Lab</th><th>User</th><th align='right'>GPU-hours (last 7d)</th><th align='right'>GPU-hours (all time)</th><th align='right'>GPU util (last 7d)</th><th align='right'>GPU util (all time)</th></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-ac8c851f</td><td align='right'>4.5</td><td align='right'>428.5</td><td align='right'>89%</td><td align='right'>72%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-0db9ced0</td><td align='right'>0.0</td><td align='right'>44022.1</td><td align='right'>—</td><td align='right'>60%</td></tr>
<tr style='background-color:#d8efef'><td>witter-lab</td><td>user-554c620c</td><td align='right'>0.0</td><td align='right'>33413.1</td><td align='right'>—</td><td align='right'>74%</td></tr>
<tr style='background-color:#e3e1f1'><td>nerenberg-lab</td><td>user-7eb22d7c</td><td align='right'>0.0</td><td align='right'>15715.6</td><td align='right'>—</td><td align='right'>81%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-e67a8f7c</td><td align='right'>0.0</td><td align='right'>9380.5</td><td align='right'>—</td><td align='right'>69%</td></tr>
<tr style='background-color:#d8efef'><td>witter-lab</td><td>user-d58f5a15</td><td align='right'>0.0</td><td align='right'>964.0</td><td align='right'>—</td><td align='right'>13%</td></tr>
<tr style='background-color:#e3e1f1'><td>nerenberg-lab</td><td>user-fedb5feb</td><td align='right'>0.0</td><td align='right'>322.5</td><td align='right'>—</td><td align='right'>45%</td></tr>
<tr style='background-color:#e3e1f1'><td>nerenberg-lab</td><td>user-6bb5f332</td><td align='right'>0.0</td><td align='right'>200.0</td><td align='right'>—</td><td align='right'>70%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-7d156b54</td><td align='right'>0.0</td><td align='right'>145.0</td><td align='right'>—</td><td align='right'>29%</td></tr>
<tr style='background-color:#d8efef'><td>witter-lab</td><td>user-f5bf0d80</td><td align='right'>0.0</td><td align='right'>65.0</td><td align='right'>—</td><td align='right'>33%</td></tr>
<tr style='background-color:#e3e1f1'><td>nerenberg-lab</td><td>user-b12dc074</td><td align='right'>0.0</td><td align='right'>26.5</td><td align='right'>—</td><td align='right'>57%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-750df826</td><td align='right'>0.0</td><td align='right'>10.0</td><td align='right'>—</td><td align='right'>42%</td></tr>
<tr style='background-color:#fbebf1'><td>gillen-lab</td><td>user-d21e03f5</td><td align='right'>0.0</td><td align='right'>5.0</td><td align='right'>—</td><td align='right'>68%</td></tr>
<tr style='background-color:#ede0f3'><td>dodds-lab</td><td>user-95096f35</td><td align='right'>0.0</td><td align='right'>4.0</td><td align='right'>—</td><td align='right'>34%</td></tr>
<tr style='background-color:#e3e1f1'><td>nerenberg-lab</td><td>user-87cc74d1</td><td align='right'>0.0</td><td align='right'>2.0</td><td align='right'>—</td><td align='right'>45%</td></tr>
<tr style='background-color:#f3e0e6'><td>orrison-lab</td><td>user-c110ff4b</td><td align='right'>0.0</td><td align='right'>1.0</td><td align='right'>—</td><td align='right'>81%</td></tr>
<tr style='background-color:#dfeaf8'><td>batta-lab</td><td>user-1b9ffded</td><td align='right'>0.0</td><td align='right'>0.5</td><td align='right'>—</td><td align='right'>100%</td></tr>
<tr style='background-color:#dfeaf8'><td>batta-lab</td><td>user-2087d373</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#dfeaf8'><td>batta-lab</td><td>user-58bad794</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#fce8e0'><td>enkavi-lab</td><td>user-1137e2f7</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#fce8e0'><td>enkavi-lab</td><td>user-c21bdaa4</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#fcf0d8'><td>gelman-lab</td><td>user-1f45dcbc</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#fbebf1'><td>gillen-lab</td><td>user-b89a87ef</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#fbebf1'><td>gillen-lab</td><td>user-f935e582</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#d8ecd8'><td>ibarragarciapadilla-lab</td><td>user-3cfc41a3</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#d8ecd8'><td>ibarragarciapadilla-lab</td><td>user-40b4d372</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#d8ecd8'><td>ibarragarciapadilla-lab</td><td>user-dad71a72</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#d8ecd8'><td>ibarragarciapadilla-lab</td><td>user-eec7ffae</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#fae3e3'><td>kao-lab</td><td>user-964f71b2</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#e0f0f3'><td>lee-lab</td><td>user-cc2dcb8d</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#f3e4e0'><td>narla-lab</td><td>user-4de906e9</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#e3e1f1'><td>nerenberg-lab</td><td>user-d0d00610</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#f3e0e6'><td>orrison-lab</td><td>user-8db344ea</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#ede5e4'><td>ritz-lab</td><td>user-2d24ef25</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#ede5e4'><td>ritz-lab</td><td>user-37f252dd</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#ede5e4'><td>ritz-lab</td><td>user-4a771e4a</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#ede5e4'><td>ritz-lab</td><td>user-938729e2</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#e0f3e7'><td>tan-lab</td><td>user-74ff0ebc</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#e0f3e7'><td>tan-lab</td><td>user-757a321c</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
<tr style='background-color:#ededec'><td>unknown</td><td>user-bcd94aaa</td><td align='right'>0.0</td><td align='right'>0.0</td><td align='right'>—</td><td align='right'>—</td></tr>
</table>

## Usage over time

Charts below cover the trailing 7 days: **2026-12-20 23:30 to 2026-12-27 23:30** (PST).

![CPU allocation over time](assets/cpu_alloc.png)

![GPU allocation over time](assets/gpu_alloc_util.png)

Each named lab has its own color. Solid = utilized by lab, hatched = allocated but idle or unmeasured, gray = usage not traceable to a lab, dashed line = cluster capacity. Zero-usage legend entries are omitted.

Attribution combines `nvidia-smi`'s process listing with Slurm's GPU-to-job binding record; the latter caught **1** readings the former missed.
Allocation counts include all nodes of each job, including corrected historical totals. Before October 2, 2026, utilization sampling could skip nodes in compressed hostlists; those missing readings cannot be reconstructed and do not establish that the GPUs were idle.
GPU-hour estimates credit at most one 30-minute interval per sample; collector outages are not extrapolated. CPU utilization is weighted by the allocated cores of jobs with observed counters.

## Queue

![Queue wait time](assets/queue_wait.png)

"Pending" here means Slurm is actively scoring the job (has a `sprio` priority) - excludes jobs blocked on a dependency or array-task throttle.

## CPU usage vs. GPU usage

![CPU usage vs GPU usage, decayed](assets/cpu_gpu_usage.png)

One point per user per snapshot (n=1), usage decayed on Slurm's ~7-day fairshare half-life.

GPU usage is weighted into fairshare priority on this cluster (`TRESBillingWeights`/`PriorityWeightTRES` set).

## Weekly archives

Dated snapshots of this dashboard, one per fully-elapsed calendar week:

- [2026-12-21_2026-12-27](archive/2026-12-21_2026-12-27/README.md)
- [2026-12-14_2026-12-20](archive/2026-12-14_2026-12-20/README.md)
- [2026-12-07_2026-12-13](archive/2026-12-07_2026-12-13/README.md)
- [2026-11-30_2026-12-06](archive/2026-11-30_2026-12-06/README.md)
- [2026-11-23_2026-11-29](archive/2026-11-23_2026-11-29/README.md)
- [2026-11-16_2026-11-22](archive/2026-11-16_2026-11-22/README.md)
- [2026-11-09_2026-11-15](archive/2026-11-09_2026-11-15/README.md)
- [2026-11-02_2026-11-08](archive/2026-11-02_2026-11-08/README.md)
- [2026-10-26_2026-11-01](archive/2026-10-26_2026-11-01/README.md)
- [2026-10-19_2026-10-25](archive/2026-10-19_2026-10-25/README.md)
- [2026-10-12_2026-10-18](archive/2026-10-12_2026-10-18/README.md)
- [2026-10-05_2026-10-11](archive/2026-10-05_2026-10-11/README.md)
- [2026-09-28_2026-10-04](archive/2026-09-28_2026-10-04/README.md)
- [2026-09-21_2026-09-27](archive/2026-09-21_2026-09-27/README.md)
- [2026-09-14_2026-09-20](archive/2026-09-14_2026-09-20/README.md)
- [2026-09-07_2026-09-13](archive/2026-09-07_2026-09-13/README.md)
- [2026-08-31_2026-09-06](archive/2026-08-31_2026-09-06/README.md)
- [2026-08-24_2026-08-30](archive/2026-08-24_2026-08-30/README.md)
- [2026-08-17_2026-08-23](archive/2026-08-17_2026-08-23/README.md)
- [2026-08-10_2026-08-16](archive/2026-08-10_2026-08-16/README.md)
- [2026-08-03_2026-08-09](archive/2026-08-03_2026-08-09/README.md)

## Recommendations

1. **Escalate on sustained low utilization** (see table and scatter above). Needs a utilization threshold (e.g. <20% mean over 50+ GPU-hours) and a grace period, then either a soft nudge (Slack/email) or a hard QOS penalty (`sacctmgr modify qos ... set Priority-=<n>`). Neither exists yet - this is read-only signal, not enforced policy.

