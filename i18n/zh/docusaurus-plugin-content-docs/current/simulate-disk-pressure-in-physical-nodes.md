---
title: 模拟磁盘故障
---

本文主要介绍如何使用 Chaosd 模拟磁盘故障场景。使用该功能，你可以在物理机器上模拟磁盘读写负载（通过 [dd](https://man7.org/linux/man-pages/man1/dd.1.html)），或磁盘填充（通过 [dd](https://man7.org/linux/man-pages/man1/dd.1.html)，或 [fallocate](https://man7.org/linux/man-pages/man1/fallocate.1.html)）。

:::info

**Chaosd v1.5.0 及以上版本**

磁盘读写负载会在完成指定数据量或 `duration` 到期时停止，以先发生者为准。时长可使用 `30s`、`1m` 等格式，空值表示不设置负载截止时间。v1.5.0 修复了这一截止时间行为，命令行和服务模式均适用，磁盘填充不适用。

在 Chaosd v1.7.1 中，`size` 的纯整数表示 MiB。例如，`1` 和 `1M` 均表示 1,048,576 字节。`1G` 表示 1,073,741,824 字节，`1GB` 表示 1,000,000,000 字节。

:::

在创建磁盘故障实验前，可运行以下命令行查看 Chaosd 支持的磁盘故障类型：

```bash
chaosd attack disk -h
```

目前 Chaosd 支持创建磁盘读负载实验、磁盘写负载实验、磁盘填充实验。

要使用服务模式创建实验，你需要以服务模式运行 Chaosd，然后向 Chaosd 服务的路径 `/api/attack/disk` 发送 `POST` HTTP 请求：

```bash
chaosd server --port 31767
```

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{fault-configuration}'
```

在上述命令中，你需要按照故障类型在 `fault-configuration` 中进行配置。有关对应的配置参数和示例，请参考下文中各个类型故障的相关参数说明。

:::info

在运行实验时，请注意保存实验的 UID 信息。当要结束 UID 对应的实验时，需要向 Chaosd 服务的路径 `/api/attack/{uid}` 发送 `DELETE` HTTP 请求。

:::

## 模拟磁盘读负载场景

### 模拟磁盘读负载相关参数说明

| 配置项 | 配置缩写 | 服务模式字段 | 说明 | 类型 | 值 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | 实验的行为 | string 类型 | 设置为 "read-payload" |
| `path` | p | path | 指定所读数据的文件路径。如果没有设置此参数，或者设置参数值为空字符串，Chaosd 则从目录 "/" 所挂载的虚拟磁盘文件读取。根据读取文件的权限不同，会需要你使用一定的权限运行本程序 | string 类型 | 默认值为 `""` |
| `process-num` | n | payload-process-num | 指定使用多少个并发运行的 [dd](https://man7.org/linux/man-pages/man1/dd.1.html) 进程执行程序 | uint8 类型 | 范围为 `1` 到 `255`，默认值为 `1`。 |
| `size` | s | size | 指定读取多少数据。该值为多个 dd 读数据的总量 | string 类型 | 必填。使用正数容量，例如 `100MiB`。每个进程至少分到 1 字节。 |
| `duration` | 无 | duration | 读写负载的最长执行时间，例如 `30s`。完成指定数据量后可提前结束。 | string 类型 | 立即执行时可省略，填写时必须为正时长，例如 `30s`。 |

### 使用命令行模式模拟磁盘读负载场景

模拟磁盘读负载为一次性操作，因此实验不需要恢复。

具体命令如下所示：

```bash
chaosd attack disk add-payload read -h
```

运行以下命令，模拟磁盘读负载：

```bash
chaosd attack disk add-payload read -s 1000G -n 7 -p /dev/zero
```

### 使用服务模式模拟磁盘读负载场景

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{"action":"read-payload","path":"/dev/zero", "payload-process-num":7,"size":"1000G"}'
```

## 模拟磁盘写负载场景

### 模拟磁盘写负载相关参数说明

| 配置项 | 配置缩写 | 服务模式字段 | 说明 | 类型 | 值 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | 实验的行为 | string 类型 | 设置为 "write-payload" |
| `path` | p | path | 指定所写数据的文件路径。如果没有设置此参数，或者设置参数值为空字符串，则会在程序执行目录下创建一个临时文件。根据写入文件的权限不同，会需要你使用一定的权限运行本程序 | string 类型 | 默认值为 `""` |
| `process-num` | n | payload-process-num | 指定使用多少个并发运行的 [dd](https://man7.org/linux/man-pages/man1/dd.1.html) 进程执行程序 | uint8 类型 | 范围为 `1` 到 `255`，默认值为 `1`。 |
| `size` | s | size | 指定写入多少数据，该值为多个 dd 写数据的总量 | string 类型 | 必填。使用正数容量，例如 `100MiB`。每个进程至少分到 1 字节。 |
| `duration` | 无 | duration | 读写负载的最长执行时间，例如 `30s`。完成指定数据量后可提前结束。 | string 类型 | 立即执行时可省略，填写时必须为正时长，例如 `30s`。 |

### 使用命令行模式模拟磁盘写负载场景

具体命令如下所示：

```bash
chaosd attack disk add-payload write -h
```

运行以下命令，模拟磁盘写负载：

```bash
chaosd attack disk add-payload write -s 2G -n 8
```

### 使用服务模式模拟磁盘写负载场景

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{"action":"write-payload","path":"/tmp/test", "payload-process-num":7,"size":"1000G"}'
```

## 模拟磁盘填充场景

### 模拟磁盘填充相关参数说明

| 配置项 | 配置缩写 | 服务模式字段 | 说明 | 类型 | 值 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | — | action | 实验的行为 | string 类型 | 设置为 "fill" |
| `fallocate` | f | fallocate | 使用 `fallocate` 预留空间，或通过 `dd` 写入零值。 | bool 类型 | 命令行和 HTTP 接口默认值均为 `true`。使用 `dd` 时请指定 `--fallocate=false`。 |
| `path` | p | path | 指定所写数据的文件路径。如果没有设置此参数，或者设置参数值为空字符串，则会在程序执行目录下创建一个临时文件。根据写入文件的权限不同，会需要你使用一定的权限运行本程序 | string 类型 | 默认值为 `""` |
| `percent` | c | percent | 指定填充多少百分比磁盘 | string 类型 | `1` 到 `100` 之间的整数，例如 `50` 或 `50%`。使用该字段时请省略 `size`。 |
| `size` | s | size | 指定写入多少数据 | string 类型 | 正数容量，例如 `1GiB`。`size` 和 `percent` 必须且只能指定一个。 |

### 使用命令行模式模拟磁盘填充场景

具体命令如下所示：

通过 [PhysicalMachineChaos](simulate-physical-machine-chaos.md) 填充磁盘时，必须指定 `disk-fill.size`。该操作没有 `percent` 字段，`fill-by-fallocate` 默认为 `false`。

```bash
chaosd attack disk fill -h
```

运行以下命令，模拟磁盘填充：

```bash
chaosd attack disk fill -c 50
```

### 使用服务模式模拟磁盘填充场景

```bash
curl -X POST 172.16.112.130:31767/api/attack/disk -H "Content-Type:application/json" -d '{"action":"fill","path":"/tmp/test", "fallocate":true,"percent":"50"}'
```
