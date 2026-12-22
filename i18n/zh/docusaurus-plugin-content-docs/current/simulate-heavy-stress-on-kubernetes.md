---
title: 模拟压力场景
---

## StressChaos 介绍

Chaos Mesh 提供的 StressChaos 实验类型可用于模拟容器内压力的场景。本文档介绍如何创建 StressChaos 实验以及相关的配置文件说明。

你可以在 Chaos Dashboard 中创建实验，也可以使用 YAML 配置文件的方式创建实验。

## 使用 Chaos Dashboard 创建实验

1. 打开 Chaos Dashboard 面板，单击实验页面中“**新的实验**”按钮创建实验：

   ![创建实验](./img/create-new-exp.png)

2. 在“**选择目标**”区域选择“**压力测试**”，然后填写实验内容，配置字段详见[配置说明](#字段说明)中的介绍。

   ![StressChaos 实验](./img/stresschaos-exp.png)

3. 填写实验信息，指定实验范围以及计划的实验运行时间：

   ![实验信息](./img/exp-info.png)

4. 提交实验。

## 使用 YAML 方式创建实验

1. 将实验配置写入到 YAML 配置文件中。本文档以 `memory-stress.yaml` 文件为例，内容如下所示：

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: StressChaos
   metadata:
     name: memory-stress-example
     namespace: chaos-mesh
   spec:
     mode: one
     selector:
       labelSelectors:
         'app': 'app1'
     stressors:
       memory:
         workers: 4
         size: '256MB'
   ```

   在选中的容器中，4 个 worker 各分配 64 MB 内存，并持续占用这些内存直到实验结束。

2. 准备好配置文件后，使用 `kubectl` 创建实验，命令如下：

   ```bash
   kubectl apply -f memory-stress.yaml
   ```

### 字段说明

以上 YAML 配置文件中的字段说明如下：

| 参数 | 类型 | 说明 | 默认值 | 是否必填 | 示例 |
| --- | --- | --- | --- | --- | --- |
| duration | string | 指定具体实验的持续时间 | 无 | 否 | `30s` |
| stressors | [Stressors](#stressors) | 指定 `cpu`、`memory` 或同时指定两者。 | 无 | `stressngStressors` 为空时必填 |  |
| stressngStressors | string | 用于传入 `stress-ng` 原始参数的实验性字段，使用限制见下文。 | 无 | 省略 `stressors` 时必填 |  |
| mode | string | 指定实验的运行方式，可选择的方式包括：`one`（表示随机选出一个符合条件的 Pod）、`all`（表示选出所有符合条件的 Pod）、`fixed`（表示选出指定数量且符合条件的 Pod）、`fixed-percent`（表示选出占符合条件的 Pod 中指定百分比的 Pod）、`random-max-percent`（表示选出占符合条件的 Pod 中不超过指定百分比的 Pod） | 无 | 是 | `one` |
| value | string | 取决于 `mode` 的配置，为 `mode` 提供对应的参数。例如，当你将 `mode` 配置为 `fixed-percent` 时，`value` 用于指定 Pod 的百分比 | 无 | 否 | 1 |
| containerNames | []string | 指定注入的容器名称 | 无 | 否 | `["nginx"]` |
| selector | struct | 指定注入故障的目标 Pod，详情请参考[定义实验范围](./define-chaos-experiment-scope.md) | 无 | 是 |  |

:::warning

请使用 `stressors` 并省略 `stressngStressors`。当 `stressngStressors` 非空时，配置可以通过 webhook 校验，但控制器会跳过 `stressors`，也不会向 Chaos Daemon 发送 CPU 或内存压力参数，导致实验启动后没有产生负载。

:::

#### Stressors

| 参数   | 类型                              | 说明                | 默认值 | 是否必填 | 示例 |
| ------ | --------------------------------- | ------------------- | ------ | -------- | ---- |
| memory | [MemoryStressor](#memorystressor) | 指定内存压力的参数  | 无     | 否       |      |
| cpu    | [CPUStressor](#cpustressor)       | 指定 CPU 压力的参数 | 无     | 否       |      |

##### MemoryStressor

| 参数 | 类型 | 说明 | 默认值 | 是否必填 | 示例 |
| --- | --- | --- | --- | --- | --- |
| workers | int | 分配内存的 worker 数量。 |  | 是 | `4` |
| size | string | 所有 worker 分配的内存总量。填写不带空格的正数容量，或 `1%` 到 `100%` 之间的整数百分比。百分比以 memStress 读取的系统总内存为基数，计算结果可能超过容器的内存限制。 |  | 是，但也可通过 `options` 中的 `--size` 指定 | `256MB` 或 `25%` |
| time | string | 从 Chaos Mesh 2.8.9 开始支持。内存用量线性增长至 `size` 所需的时间。达到目标后，worker 会占用这些内存直到实验结束。 | 立即分配 | 否 | `10s` |
| options | 字符串数组 | 传递给 memStress 的额外参数。若某个参数也有对应的字段，以 `options` 中的值为准。 |  | 否 | `["--time", "10s"]` |
| oomScoreAdj | int | 调整 Linux 内存不足时终止 memStress 进程的可能性。取值范围为 `-1000` 到 `1000`。值越大，memStress 越容易被终止。 | `0` 表示沿用继承的值 | 否 | `-1000` |

:::info

为避免因 `stress-ng` 施加读写压力而造成的高 CPU 负载，Chaos Mesh 使用 [memStress](https://github.com/chaos-mesh/memStress) 模拟内存压力的方法。这是因为 memStress 模拟内存压力的方法会占用实际内存，而不是对内存施加读写压力。

:::

##### CPUStressor

| 参数 | 类型 | 说明 | 默认值 | 是否必填 | 示例 |
| --- | --- | --- | --- | --- | --- |
| workers | int | 指定施加 CPU 压力的线程个数 |  | 是 | `1` |
| load | int | 指定占据 CPU 的百分比。`0` 意味着没有增加额外的负载，`100` 意味着满负载。总的负载为 `workers * load`。 |  | 否 | `50` |
