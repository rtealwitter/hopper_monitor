# hopper_monitor

Archived weekly snapshot: **2026-12-14 to 2026-12-20**. Usernames are anonymized to a stable per-account pseudonym; lab names are real.

[Back to the live dashboard](../../README.md)

Samples: 336 queue snapshots, 312 GPU snapshots

## Headline

- **16.8%** of the cluster's 60 GPUs allocated, averaged across all samples
- **82.9%** average observed `nvidia-smi` utilization *when* a GPU is allocated to a job
- **43.7%** average cgroup CPU utilization *when* a CPU is allocated to a job

## Per lab / per user

<table>
<tr><th>Lab</th><th>User</th><th align='right'>GPU-hours allocated</th><th align='right'>GPU utilization</th></tr>
<tr style='background-color:#d8efef'><td>witter-lab</td><td>user-554c620c</td><td align='right'>1064.0</td><td align='right'>100%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-0db9ced0</td><td align='right'>331.0</td><td align='right'>74%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-e67a8f7c</td><td align='right'>280.0</td><td align='right'>36%</td></tr>
<tr style='background-color:#deebf4'><td>zhuang-lab</td><td>user-7d156b54</td><td align='right'>12.0</td><td align='right'>44%</td></tr>
<tr style='background-color:#ede0f3'><td>dodds-lab</td><td>user-95096f35</td><td align='right'>4.0</td><td align='right'>34%</td></tr>
<tr style='background-color:#dfeaf8'><td>batta-lab</td><td>user-2087d373</td><td align='right'>0.0</td><td align='right'>—</td></tr>
<tr style='background-color:#e0f3e7'><td>tan-lab</td><td>user-757a321c</td><td align='right'>0.0</td><td align='right'>—</td></tr>
<tr style='background-color:#ededec'><td>unknown</td><td>user-bcd94aaa</td><td align='right'>0.0</td><td align='right'>—</td></tr>
</table>

## Usage over time

Charts below cover this week: **2026-12-14 00:00 to 2026-12-21 00:00** (UTC-07:00).

![CPU allocation over time](cpu_alloc.png)

![GPU allocation over time](gpu_alloc_util.png)

Each named lab has its own color. Solid = utilized by lab, hatched = allocated but idle or unmeasured, gray = usage not traceable to a lab, dashed line = cluster capacity. Zero-usage legend entries are omitted.

Attribution combines `nvidia-smi`'s process listing with Slurm's GPU-to-job binding record; the latter caught **478** readings the former missed.
Allocation counts include all nodes of each job, including corrected historical totals. Before October 2, 2026, utilization sampling could skip nodes in compressed hostlists; those missing readings cannot be reconstructed and do not establish that the GPUs were idle.
GPU-hour estimates credit at most one 30-minute interval per sample; collector outages are not extrapolated. CPU utilization is weighted by the allocated cores of jobs with observed counters.

## Queue

![Queue wait time](queue_wait.png)

"Pending" here means Slurm is actively scoring the job (has a `sprio` priority) - excludes jobs blocked on a dependency or array-task throttle.

## CPU usage vs. GPU usage

![CPU usage vs GPU usage, decayed](cpu_gpu_usage.png)

One point per user per snapshot (n=755), usage decayed on Slurm's ~7-day fairshare half-life.

GPU usage is weighted into fairshare priority on this cluster (`TRESBillingWeights`/`PriorityWeightTRES` set).

