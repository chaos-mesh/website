---
title: Simulate Disk Faults
---

This document describes how to use Chaosd to simulate disk faults. This feature helps you simulate disk read/write load (via [dd](https://man7.org/linux/man-pages/man1/dd.1.html)) or disk fill (via [dd](https://man7.org/linux/man-pages/man1/dd.1.html) or [fallocate](https://man7.org/linux/man-pages/man1/fallocate.1.html)).

:::info

**Chaosd v1.5.0 and later**

Disk read and write workloads stop when the requested data size is reached or `duration` expires, whichever happens first. Use a duration such as `30s` or `1m`; an empty value sets no workload deadline. This deadline behavior was fixed in v1.5.0 and applies to both CLI and service mode. It does not apply to disk fill.

In Chaosd v1.7.1, a bare integer in `size` denotes MiB. For example, `1` and `1M` both mean 1,048,576 bytes. Use `1G` for 1,073,741,824 bytes or `1GB` for 1,000,000,000 bytes.

:::

Before creating an experiment, you can run the following command to check the types of disk faults that are supported by Chaosd:

```bash
chaosd attack disk -h
```

Currently, Chaosd supports creating disk read load experiments, disk write load experiments, and disk fill experiments.

To create experiments using the service mode, you need to run Chaosd in the service mode and then send a `POST` HTTP request to the `/api/attack/disk` path of the Chaosd service:

```bash
chaosd server --port 31767
```

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{fault-configuration}'
```

For the `fault-configuration` part in the above command, you need to configure it according to the fault types. For the corresponding parameters and examples, refer to the parameters of each fault type in the following sections.

:::info

When running an experiment, remember to record the UID of the experiment. When you want to end the experiment corresponding to the UID, you need to send a `DELETE` HTTP request to the `/api/attack/{uid}` path of the Chaosd service.

:::

## Simulate disk read load

Simulating disk read load is a one-time operation, so the experiment does not need to be recovered.

### Parameters for simulating disk read load

| Configuration item | Abbreviation | Service mode field | Description | Type | Value |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | Actions of the experiment | string | Set to `"read-payload"` |
| `path` | p | path | Specifies the file path to read the data. If this parameter is not specified, or the parameter value is set to an empty string, Chaosd reads from the virtual disk files mounted in the "/" directory. Depending on the permissions to read the files, you might be required to run this program using certain permissions. | string | Default: `""` |
| `process-num` | n | payload-process-num | Specifies the number of concurrently running [dd](https://man7.org/linux/man-pages/man1/dd.1.html) programs to be used. | uint8 | `1` to `255`. Defaults to `1`. |
| `size` | s | size | Specifies the volume of data to be read. It is the total size of data that dd reads. | string | Required. Use a positive size such as `100MiB` with at least one byte per process. |
| `duration` | None | duration | Maximum read/write workload duration, such as `30s`. The workload can finish earlier after processing the requested data size. | string | For immediate runs, omit this field or use a positive duration such as `30s`. |

### Simulate disk read load using the command-line mode

```bash
chaosd attack disk add-payload read -h
```

An example is as follows:

```bash
chaosd attack disk add-payload read -s 1000G -n 7 -p /dev/zero
```

### Simulate disk read load using the service mode

An example is as follows:

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{"action":"read-payload","path":"/dev/zero", "payload-process-num":7,"size":"1000G"}'
```

## Simulate disk write load

### Parameters for simulating disk write load

| Configuration item | Abbreviation | Service mode field | Description | Type | Value |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | Actions of the experiment | string | Set to `"write-payload"` |
| `path` | p | path | Specifies the file path to write the data. If this parameter is not specified, or the parameter value is set to an empty string, a temporary file will be created in the program execution directory. Depending on the permissions to write the files, you might be required to run this program using certain permissions. | string | Default: `""` |
| `process-num` | n | payload-process-num | Specifies the number of concurrently running [dd](https://man7.org/linux/man-pages/man1/dd.1.html) programs to be used. | uint8 | `1` to `255`. Defaults to `1`. |
| `size` | s | size | Specifies the volume of data to be written. It is the total size of data that dd writes. | string | Required. Use a positive size such as `100MiB` with at least one byte per process. |
| `duration` | None | duration | Maximum read/write workload duration, such as `30s`. The workload can finish earlier after processing the requested data size. | string | For immediate runs, omit this field or use a positive duration such as `30s`. |

### Simulate disk write load using the command-line mode

```bash
chaosd attack disk add-payload write -h
```

An example is as follows:

```bash
chaosd attack disk add-payload write -s 2G -n 8
```

### Simulate disk write load using the service mode

An example is as follows:

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{"action":"write-payload","path":"/tmp/test", "payload-process-num":7,"size":"1000G"}'
```

## Simulate disk fill

### Parameters for simulating disk fill

| Configuration item | Abbreviation | Service mode field | Description | Type | Value |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | Actions of the experiment | string | Set to `"fill"` |
| `fallocate` | f | fallocate | Reserve space with `fallocate` or write zeros with `dd`. | bool | Defaults to `true` in the CLI and HTTP API. Use `--fallocate=false` for `dd`. |
| `path` | p | path | Specifies the file path to write the data. If this parameter is not specified, or the parameter value is set to an empty string, a temporary file will be created in the program execution directory. Depending on the permissions to write the files, you might be required to run this program using certain permissions. | string | Default: `""` |
| `percent` | c | percent | Specifies the percentage of disk size to be filled. | string | Integer from `1` to `100`, such as `50` or `50%`. Omit `size` when using this field. |
| `size` | s | size | Specifies the volume of data to be written. | string | Positive size such as `1GiB`. Specify exactly one of `size` and `percent`. |

### Simulate disk fill using the command-line mode

For [PhysicalMachineChaos](simulate-physical-machine-chaos.md), set `disk-fill.size`. The CRD has no `percent` field for disk fill. Its `fill-by-fallocate` flag defaults to `false`.

```bash
chaosd attack disk fill -h
```

An example is as follows:

```bash
chaosd attack disk fill -c 50
```

### Simulate disk fill using the service mode

An example is as follows:

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{"action":"fill","path":"/tmp/test", "fallocate":true,"percent":"50"}'
```
