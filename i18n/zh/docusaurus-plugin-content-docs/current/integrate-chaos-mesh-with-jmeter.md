---
title: 将 Chaos Mesh 与 JMeter 集成
---

本文介绍如何在 Chaos Mesh 注入故障的同时运行 [Apache JMeter](https://jmeter.apache.org/) 负载测试，从而测量服务在故障期间、带负载情况下的表现。

单独的负载测试只能展示服务在正常条件下能承受多少流量，无法展示当某些东西出问题时，服务是否仍能保持其延迟和错误率目标。将 JMeter 与 Chaos Mesh 结合就能回答这个问题：你产生稳定的负载，注入故障，然后对比故障前、故障中、故障后服务的表现。这正是[混沌工程原则](chaos-engineering-principles.md)中描述的稳态假设，只是用负载测试工具来度量。

整体流程如下：

1. 部署一个示例 HTTP 应用。
2. 用 JMeter 产生稳定负载并记录基线。
3. 在负载运行期间用 Chaos Mesh 注入故障。
4. 对比故障前、故障中、故障后的延迟和错误率。

:::info

开始之前，请确保你具备：

- 一个已安装 Chaos Mesh 的 Kubernetes 集群。参见[使用 Helm 安装](production-installation-using-helm.mdx)。
- [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi) 5.x，需要 Java 8 或更高版本。
- 已配置好可访问集群的 `kubectl`。

如果你的集群启用了[命名空间过滤](configure-enabled-namespace.md)，请确保下文使用的命名空间允许注入故障。

:::

## 第 1 步：部署示例应用

部署一个简单的 HTTP echo 服务作为负载测试目标。将以下清单保存为 `echo-server.yaml`：

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: jmeter-demo
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo-server
  namespace: jmeter-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: echo-server
  template:
    metadata:
      labels:
        app: echo-server
    spec:
      containers:
        - name: echo-server
          image: registry.k8s.io/echoserver:1.10
          ports:
            - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: echo-server
  namespace: jmeter-demo
spec:
  selector:
    app: echo-server
  ports:
    - port: 8080
      targetPort: 8080
```

应用清单并等待 Pod 就绪：

```sh
kubectl apply -f echo-server.yaml
kubectl -n jmeter-demo rollout status deployment/echo-server
```

该 Deployment 运行三个副本，这样即使发生 Pod 级故障，仍有健康副本继续提供服务，并且 Kubernetes 会自动替换被杀死的 Pod。

在本地暴露 Service 并验证其响应：

```sh
kubectl -n jmeter-demo port-forward svc/echo-server 8080:8080
```

在另一个终端中：

```sh
curl http://localhost:8080
```

在后续步骤中保持 `port-forward` 运行。JMeter 将负载发送到 `http://localhost:8080`。

## 第 2 步：准备 JMeter 测试计划

下载开箱即用的测试计划 [jmeter-chaos-demo.jmx](/files/jmeter-chaos-demo.jmx)。它包含一个线程组，在固定时长内向目标发起 `GET /` 请求。你可以通过命令行 `-J` 属性来调整：

| 属性       | 默认值      | 含义           |
| ---------- | ----------- | -------------- |
| `host`     | `localhost` | 目标主机       |
| `port`     | `8080`      | 目标端口       |
| `threads`  | `10`        | 并发用户数     |
| `duration` | `120`       | 测试时长（秒） |

如果你更希望在 JMeter GUI 中自行构建计划，可添加一个 **Thread Group**，并在其下添加一个指向 `localhost:8080`、路径为 `/` 的 **HTTP Request** 采样器。将线程组设置为按固定时长运行，以便在你注入故障时负载持续进行。

## 第 3 步：记录基线

以非 GUI 模式对健康的服务运行 JMeter，并生成 HTML 报告：

```sh
jmeter -n -t jmeter-chaos-demo.jmx \
  -Jhost=localhost -Jport=8080 -Jthreads=10 -Jduration=60 \
  -l baseline.jtl -e -o baseline-report
```

打开 `baseline-report/index.html`。在 **Statistics** 表中，记录第 99 百分位（`p99`）响应时间和错误百分比。这些值就是你的[稳态](chaos-engineering-principles.md#定义稳态)：你期望服务在故障期间仍保持的行为。

## 第 4 步：在负载下注入网络延迟

在一个终端中启动一次更长的负载运行：

```sh
jmeter -n -t jmeter-chaos-demo.jmx \
  -Jhost=localhost -Jport=8080 -Jthreads=10 -Jduration=120 \
  -l delay.jtl -e -o delay-report
```

在负载运行期间（例如大约 30 秒后），在另一个终端注入网络延迟。将以下内容保存为 `network-delay.yaml`：

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: jmeter-network-delay
  namespace: jmeter-demo
spec:
  action: delay
  mode: all
  selector:
    namespaces:
      - jmeter-demo
    labelSelectors:
      'app': 'echo-server'
  delay:
    latency: '200ms'
    correlation: '100'
    jitter: '0ms'
  duration: '30s'
```

应用它：

```sh
kubectl apply -f network-delay.yaml
```

`duration: '30s'` 使 Chaos Mesh 在 30 秒后自动恢复故障。请选择一个明显高于基线响应时间的 `latency`，以便效果清晰可见。

运行结束后，打开 `delay-report/index.html`。**Response Times Over Time** 和 **Response Time Percentiles Over Time** 图表会显示延迟在故障窗口内上升，并在恢复后回落到基线附近。将 **Statistics** 表中的 `p99` 和错误百分比与基线对比。

## 第 5 步：在负载下注入 Pod 故障

重复负载运行，这次注入 Pod 杀死。启动负载：

```sh
jmeter -n -t jmeter-chaos-demo.jmx \
  -Jhost=localhost -Jport=8080 -Jthreads=10 -Jduration=120 \
  -l podkill.jtl -e -o podkill-report
```

在负载运行期间，将以下内容保存为 `pod-kill.yaml` 并应用：

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: jmeter-pod-kill
  namespace: jmeter-demo
spec:
  action: pod-kill
  mode: one
  selector:
    namespaces:
      - jmeter-demo
    labelSelectors:
      'app': 'echo-server'
```

```sh
kubectl apply -f pod-kill.yaml
```

`mode: one` 只杀死一个副本。在 `podkill-report/index.html` 中，观察 Pod 被杀死时错误或延迟的短暂上升，随后随着 Deployment 调度替换 Pod、其余副本继续提供服务而恢复。这用于验证单个 Pod 丢失是否能在不违反稳态的情况下被吸收。

## 第 6 步：清理

删除仍处于活动状态的实验，然后移除示例应用。删除 Chaos Mesh 实验会立即恢复注入的故障；参见[清理混沌实验](clean-up-chaos-experiments.md)。

```sh
kubectl delete -f network-delay.yaml --ignore-not-found
kubectl delete -f pod-kill.yaml --ignore-not-found
kubectl delete -f echo-server.yaml
```

完成后停止 `port-forward` 进程。

## 解读结果

对每个故障，对比三个时间窗口：注入前、故障活动期间、恢复后。要得出有意义的结论，需要有证据表明故障确实到达了目标。按照[检查混沌实验](inspect-chaos-experiments.md)所述查看实验的 conditions 和 events；当 `AllInjected` 为 `True` 时，故障已应用到每个选中的目标。

然后判断服务是否保持了稳态。如果故障期间 `p99` 或错误率超过了你可接受的阈值，你就发现了一个值得解决的韧性缺口。如果故障结束后服务迅速恢复，这就证明恢复机制在负载下有效。[混沌工程原则](chaos-engineering-principles.md)介绍了如何将这些观察组织成可检验的假设。

## 接下来

- 使用 [Grafana 数据源插件](use-grafana-data-source.md)将 JMeter 结果与 Chaos Mesh 事件的精确时间关联起来。
- 通过[将 Chaos Mesh 集成到 GitHub Actions](integrate-chaos-mesh-into-github-actions.md)在 CI 中自动运行负载加混沌的检查。
