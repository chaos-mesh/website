---
id: define-workflow-scheduling-rules
title: 定时运行工作流
---

要定时运行整个工作流，请创建一个 `Schedule` 对象，并将 `spec.type` 设为 `Workflow`。每次调度时，Chaos Mesh 都会在 `Schedule` 所在的命名空间中创建一个新的 `Workflow` 对象。

如果只需要在工作流中定时运行某个实验，可以在工作流中使用 [`Schedule` 节点](create-chaos-mesh-workflow.md#使用-yaml-文件与-kubectl-创建工作流)。

## 创建定时任务

将以下配置保存为 `workflow-schedule.yaml`。这个定时任务每 30 秒启动一次工作流。工作流只有一个 `Suspend` 节点，等待 5 秒后就会结束，不会注入故障。

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: Schedule
metadata:
  name: periodic-workflow
  namespace: default
spec:
  schedule: '@every 30s'
  type: Workflow
  concurrencyPolicy: Forbid
  historyLimit: 3
  workflow:
    entry: wait
    templates:
      - name: wait
        templateType: Suspend
        deadline: 5s
```

要定时运行自己的工作流，请将工作流 `spec` 下的内容（包括 `entry` 和 `templates`）直接复制到 `spec.workflow` 下。`entry` 的值必须与某个模板的名称一致。`Schedule` 会单独保存这份工作流定义。如果要调整后续运行的工作流，请修改 `Schedule` 中的定义。

- `schedule` 指定整个工作流的启动时间。有关 Cron 表达式和时间间隔的写法，参见[定义调度规则](define-scheduling-rules.md)。
- `concurrencyPolicy: Forbid` 表示上一次运行尚未结束时，不启动新的工作流。如果允许多次运行重叠，可以将其设为 `Allow`。
- `historyLimit: 3` 表示保留最近三次运行的记录，包括正在运行的工作流。清理更早的记录时，Chaos Mesh 会跳过尚未结束的工作流。

使用 `kubectl` 创建定时任务。

```shell
kubectl apply -f workflow-schedule.yaml
```

## 验证调度结果

等待约 30 秒后，查看该定时任务创建的工作流。

```shell
kubectl get workflows.chaos-mesh.org -n default -l managed-by=periodic-workflow
```

再等 30 秒后重新执行这条命令，应该能看到第二个工作流，名称与第一个不同。要查看某次运行的详情，参见[检查工作流状态](check-workflow-status.md)。

如果没有看到工作流，可以查看定时任务的事件。每条 `Spawned` 事件都会显示新创建的工作流名称。

```shell
kubectl describe schedules.chaos-mesh.org periodic-workflow -n default
```

## 停止调度

[暂停定时任务](define-scheduling-rules.md#暂停定时任务)后，Chaos Mesh 不再启动新的工作流，已经启动的工作流会继续运行。如果在定时任务的事件中看到 `NotSupported` 警告，表示定时任务无法暂停已经启动的工作流。

测试结束后，删除示例中的定时任务。

```shell
kubectl delete -f workflow-schedule.yaml
```
