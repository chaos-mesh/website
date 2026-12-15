---
title: 术语表
---

本文解释 Chaos Mesh 文档、实验配置和状态信息中的常用术语。资源类型、字段和状态条件保留英文原名，方便与实际配置和输出对照。

## 混沌工程

- **[混沌工程](chaos-engineering-principles.md)（Chaos Engineering）**：通过受控实验，评估系统在受到扰动时的表现。
- **稳态（Steady State）**：系统在给定负载下的正常表现。
- **基线（Baseline）**：在已知条件下获得的一组测量结果，用于和实验期间的观测结果进行比较。
- **假设（Hypothesis）**：对系统受到扰动后会有何表现的预测。提出假设时，需要明确什么样的观测结果会推翻这一预测。
- **混沌实验（Chaos Experiment）**：通过引入扰动并观察系统的响应来检验假设。在 Chaos Mesh 中，实验资源描述要注入的故障及其作用目标。
- **[故障注入](basic-features.md#故障注入)（Fault Injection）**：在系统中人为引入受控扰动的过程。
- **爆炸半径（Blast Radius）**：故障可能造成影响的全部范围。即使 Chaos Mesh 只对选定的目标注入故障，依赖这些目标的服务和用户也可能受到影响。

## 组件与工具

有关各组件如何协作，请参阅[架构概览](overview.md#架构概览)。

- **Chaos Controller Manager**：通过 Kubernetes API 监听 Chaos Mesh 资源的变化，协调实验调度、故障注入和恢复。
- **[Chaos Daemon](chaos-daemon-privileged-mode.md)**：以 DaemonSet 方式部署在 Kubernetes 节点上的组件，根据控制器的请求对节点和工作负载执行操作。
- **[Chaos Dashboard](access-dashboard.md)**：用于创建、管理和观察混沌实验的 Web 界面。
- **[Chaosd](chaosd-overview.md)**：独立的 Linux 主机故障注入工具，提供命令行和 HTTP API。在[物理机实验](simulate-physical-machine-chaos.md)中，控制器向目标主机上的 Chaosd 服务发送请求。

## 实验配置

### 故障类型与动作

资源类型（`kind`）决定实验的类型。当一种实验支持多种操作时，`action` 指定具体执行的动作。

### 目标选择

对于使用[选择器](define-chaos-experiment-scope.md)的实验，Chaos Mesh 先确定候选目标，再从中选出实际注入故障的目标。

- **选择器（`selector`）**：定义哪些资源符合条件。
- **模式（`mode`）**：决定从候选目标中选取多少个目标，以及如何选取。
- **取值（`value`）**：指定当前模式需要的数量或百分比。百分比以候选目标总数为基数。

### 持续时间

对于单独运行且故障持续生效的实验，`duration` 从创建实验资源时开始计算，到期后 Chaos Mesh 开始撤销故障。由于注入故障需要时间，故障实际生效的时间可能比 `duration` 短。详情请参阅[运行混沌实验](run-a-chaos-experiment.md)。

## 调度与编排

- **[定时任务](define-scheduling-rules.md)（`Schedule`）**：按照时间规则创建实验或工作流。
- **[工作流](create-chaos-mesh-workflow.md)（`Workflow`）**：定义实验、检查和其他任务之间的执行关系，包括哪些步骤串行执行、哪些步骤并行执行。
- **模板（Template）**：定义工作流中某个步骤的名称、类型和配置。
- **[工作流节点](check-workflow-status.md)（`WorkflowNode`）**：模板的一次执行实例。节点状态记录这次执行的进度。
- **执行时限（`deadline`）**：工作流模板中规定的节点最长运行时间。工作流内的实验通过模板的 `deadline` 设置时限，单独运行的实验使用 `duration`。
- **[状态检查](status-check-in-workflow.md)（`StatusCheck`）**：依据预设条件判断 HTTP 响应是否符合预期。在工作流中将 `abortWithStatusCheck` 设为 `true` 后，检查未通过时会中止工作流。

## 实验状态

Chaos Dashboard 显示实验的整体进度。实验资源的 `status.conditions` 则分别记录目标选择、故障注入和恢复等情况。详情请参阅[检查实验结果](inspect-chaos-experiments.md)。

### Dashboard 中的状态

- **注入中（Injecting）**：Chaos Mesh 正在选择目标或等待故障注入完成。
- **运行中（Running）**：实验仍在进行，Chaos Mesh 已向所有选定目标注入故障。
- **已暂停（Paused）**：实验暂停。暂停时，Chaos Mesh 会开始撤销持续生效的故障。
- **已结束（Finished）**：持续生效的故障已到期并撤销，或一次性动作已在所有目标上执行完毕。

### 实验资源的状态条件

每个条件描述实验的一个方面。各条件为 `True` 时的含义如下。

- **`Selected`**：Chaos Mesh 已记录选定的目标。
- **`AllInjected`**：所有目标的记录都处于已注入状态。
- **`AllRecovered`**：所有目标的记录都处于未注入状态（`Not Injected`）。在故障注入开始前，这个条件也可能成立。
- **`Paused`**：实验已标记为暂停，Chaos Mesh 可能还在撤销故障。

`AllRecovered` 反映的是故障记录。应用本身可能需要更长时间才能恢复。要确认应用是否已经恢复，需要将应用的实际指标与稳态范围进行比较。
