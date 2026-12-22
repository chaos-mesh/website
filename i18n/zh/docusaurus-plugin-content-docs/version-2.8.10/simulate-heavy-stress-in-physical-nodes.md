---
title: 模拟压力场景
---

Chaosd 使用 `stress-ng` 产生 CPU 压力，使用 [memStress](https://github.com/chaos-mesh/memStress) 产生内存压力。下文的命令行和 HTTP 参数适用于 Chaosd v1.7.1。通过 Kubernetes 创建实验时，请参考 [PhysicalMachineChaos](simulate-physical-machine-chaos.md)。

在创建压力实验前，可运行以下命令查看 Chaosd 支持的压力实验类型：

```bash
chaosd attack stress --help
```

目前 Chaosd 支持创建 CPU 压力实验和内存压力实验。

要使用服务模式创建实验，你需要以服务模式运行 Chaosd，然后向 Chaosd 服务的路径 `/api/attack/stress` 发送 `POST` HTTP 请求：

```bash
chaosd server --port 31767
```

```bash
curl -X POST 172.16.112.130:31767/api/attack/stress -H "Content-Type:application/json" -d '{fault-configuration}'
```

在上述命令中，你需要按照故障类型在 `fault-configuration` 中进行配置。有关对应的配置参数和示例，请参考下文中各个类型故障的相关参数说明。

:::info

在运行实验时，请注意保存实验的 UID 信息。当要结束 UID 对应的实验时，需要向 Chaosd 服务的路径 `/api/attack/{uid}` 发送 `DELETE` HTTP 请求。

:::

## 模拟 CPU 压力场景

### 模拟 CPU 压力相关参数说明

| 配置项 | 配置缩写 | 服务模式字段 | 说明 | 类型 | 值 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | 实验的行为 | string 类型 | 设置为 "cpu" |
| `load` | l | load | 每个 worker 的 CPU 负载百分比。 | int 类型 | 从 v1.7 开始必填，范围为 `1` 到 `100`。 |
| `workers` | w | workers | 指定用于生成 CPU 压力的 worker 数量 | int 类型 | 从 v1.7 开始必填，取值为非零整数。 |
| `options` | o | options | CPU 压测的额外 `stress-ng` 参数。 | string[] | 可选。命令行使用逗号分隔，HTTP 使用 JSON 数组。 |

### 使用命令行模式模拟 CPU 压力场景

运行以下命令可查看模拟 CPU 压力场景支持的配置：

```bash
chaosd attack stress cpu --help
```

示例如下：

```bash
chaosd attack stress cpu --workers 2 --load 10
```

### 使用服务模式模拟 CPU 压力场景

向 Chaosd 服务的路径 `/api/attack/stress` 发送 `POST` HTTP 请求，并配置如下 `fault-configuration`：

```bash
curl -X POST 172.16.112.130:31767/api/attack/stress -H "Content-Type:application/json" -d '{"load":10, "action":"cpu","workers":1}'
```

## 模拟内存压力场景

### 模拟内存压力相关参数说明

| 配置项 | 配置缩写 | 服务模式字段 | 说明 | 类型 | 值 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | 实验的行为 | string 类型 | 设置为 "mem" |
| `size` | s | size | 所有 worker 合计分配的内存。 | string 类型 | 必填。使用 `100MiB` 等不带空格的固定容量。纯数字表示字节数。 |
| `workers` | w | workers | 指定用于生成内存压力的 worker 数量 | int 类型 | 正整数，默认值为 `1`。每个 worker 至少分到 1 字节。 |
| `time` | — | time | 从开始分配到达到目标容量的时间。 | string | 非负时长，例如 `5s`。默认值为 `0s`，表示立即分配。 |

:::info

`chaosd attack stress mem` 的 `--workers` 参数在 chaosd v1.6.0 中恢复支持。如果使用更早版本的 chaosd，则不支持该参数。

从 v1.7 开始，请将内存百分比改为固定总量，将 `options` 中的内存增长时间移至 `time`，并省略内存压测的 `options`。v1.7.1 也接受空 JSON 数组。CPU 压测仍可使用 `options`。

:::

### 使用命令行模式模拟内存压力场景

运行以下命令可查看模拟内存压力场景支持的配置：

```bash
chaosd attack stress mem --help
```

示例如下：

```bash
chaosd attack stress mem --workers 2 --size 100MiB --time 5s
```

两个 worker 各用 5 秒分配 50 MiB，随后保持占用，直到实验恢复。定时实验的单次运行时长由 `duration` 控制。

在运行实验时，你需要保存实验的 UID 信息。当不再需要某个压力模拟时，可使用 `recover` 终止对应的 UID 实验：

```bash
chaosd recover c2bff2f5-3aac-4ace-b7a6-322946ae6f13
```

### 使用服务模式模拟内存压力场景

向 Chaosd 服务的路径 `/api/attack/stress` 发送 `POST` HTTP 请求，并配置如下 `fault-configuration`：

```bash
curl -X POST 172.16.112.130:31767/api/attack/stress -H "Content-Type:application/json" -d '{"action":"mem","workers":2,"size":"100MiB","time":"5s"}'
```
