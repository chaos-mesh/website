---
title: Simulate Stress Scenarios
---

Chaosd uses `stress-ng` for CPU stress and [memStress](https://github.com/chaos-mesh/memStress) for memory stress. The CLI and HTTP parameters below apply to Chaosd v1.7.1. For Kubernetes manifests, see [PhysicalMachineChaos](simulate-physical-machine-chaos.md).

Before creating stress experiments, you can run the following command to view the stress experiment types supported by Chaosd:

```bash
chaosd attack stress --help
```

Currently, Chaosd supports creating CPU stress experiments and memory stress experiments.

To create experiments using the service mode, you need to run Chaosd in the service mode and then send a `POST` HTTP request to the `/api/attack/stress` path of the Chaosd service:

```bash
chaosd server --port 31767
```

```bash
curl -X POST 172.16.112.130:31767/api/attack/stress -H "Content-Type:application/json" -d '{fault-configuration}'
```

For the `fault-configuration` part in the above command, you need to configure it according to the fault types. For the corresponding parameters and examples, refer to the parameters of each fault type in the following sections.

:::info

When running an experiment, remember to record the UID of the experiment. When you want to end the experiment corresponding to the UID, you need to send a `DELETE` HTTP request to the `/api/attack/{uid}` path of the Chaosd service.

:::

## Simulate CPU stress

### Parameters for simulating CPU stress

| Configuration item | Abbreviation | Service mode field | Description | Type | Value |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | Actions of the experiment | string | Set to "cpu". |
| `load` | l | load | CPU load percentage per worker. | int | Required since v1.7. Use `1` through `100`. |
| `workers` | w | workers | Specifies the number of workers used to create CPU stress. | int | Required since v1.7. Use a nonzero integer. |
| `options` | o | options | Extra `stress-ng` arguments for CPU stress. | string[] | Optional. Separate CLI values with commas. Send a JSON array over HTTP. |

### Simulate CPU stress using the command-line mode

To view the configuration items supported by the CPU stress simulation, run the following command:

```bash
chaosd attack stress cpu --help
```

An example is as follows:

```bash
chaosd attack stress cpu --workers 2 --load 10
```

### Simulate CPU stress using the service mode

Send a `POST` HTTP request to the `/api/attack/stress` path of the Chaosd service with the following `fault-configuration`:

```bash
curl -X POST 172.16.112.130:31767/api/attack/stress -H "Content-Type:application/json" -d '{"load":10, "action":"cpu","workers":1}'
```

## Simulate memory stress

### Parameters for simulating memory stress

| Configuration item | Abbreviation | Service mode field | Description | Type | Value |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | Actions of the experiment | string | Set to "mem". |
| `size` | s | size | Total memory shared across all workers. | string | Required. Use a fixed size such as `100MiB` without spaces. Bare numbers are bytes. |
| `workers` | w | workers | Specifies the number of workers used to create memory stress. | int | Positive integer. Defaults to `1`. Allow at least one byte per worker. |
| `time` | — | time | Time to reach the target allocation. | string | Non-negative duration, such as `5s`. Defaults to `0s` (immediate). |

:::info

The `--workers` flag for `chaosd attack stress mem` was restored in chaosd v1.6.0. If you use an earlier version of chaosd, this flag is not available.

Since v1.7, replace memory percentages with a fixed total size and move ramp settings from `options` to `time`. Omit `options` for memory stress. In v1.7.1, an empty JSON array is also accepted. CPU stress still accepts `options`.

:::

### Simulate memory stress using the command-line mode

To view the configuration items supported by the memory stress simulation, run the following command:

```bash
chaosd attack stress mem --help
```

An example is as follows:

```bash
chaosd attack stress mem --workers 2 --size 100MiB --time 5s
```

Each worker allocates 50 MiB over five seconds, then holds it until recovery. For scheduled runs, `duration` controls how long each run lasts.

When running the experiment, you need to save the uid information of the experiment. When a stress simulation is not needed, you can use `recover` to terminate the uid-related experiment:

```bash
chaosd recover c2bff2f5-3aac-4ace-b7a6-322946ae6f13
```

### Simulate memory stress using the service mode

Send a `POST` HTTP request to the `/api/attack/stress` path of the Chaosd service with the following `fault-configuration`:

```bash
curl -X POST 172.16.112.130:31767/api/attack/stress -H "Content-Type:application/json" -d '{"action":"mem","workers":2,"size":"100MiB","time":"5s"}'
```
