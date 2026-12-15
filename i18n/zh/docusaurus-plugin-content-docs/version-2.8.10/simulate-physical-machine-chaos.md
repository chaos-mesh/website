---
title: 使用 Chaos Mesh 创建物理机故障
---

本文档介绍如何在 Chaos Mesh 中创建 PhysicalMachineChaos 混沌实验，以模拟物理机或虚拟机中的网络、磁盘、压力、JVM、时间等故障。

## PhysicalMachineChaos 介绍

从 Chaos Mesh 2.8.10 开始，启用安全模式时，操作物理机的用户还需要在集群范围内拥有对 `chaos-mesh.org` API 组中 `physicalmachinechaos` 资源的 `use` 权限。详见[管理用户权限](./manage-user-permissions.md)。如果自行配置 RBAC，请为控制器授予对该组中 `physicalmachinechaos` 和 `workflownodes` 的集群级 `use` 权限。

PhysicalMachineChaos 用于在物理机或虚拟机中模拟网络、磁盘、压力、JVM、时间等故障。在使用 Chaos Mesh 的 PhysicalMachineChaos 功能之前，你需要在物理机或虚拟机上部署 Chaosd。Chaosd 与 Chaos Mesh 独立发布，下表列出了每个 Chaos Mesh 次版本对应的 Chaosd 版本：

| Chaos Mesh 版本 | Chaosd 版本   |
| :-------------- | :------------ |
| v2.1.x          | v1.1.x        |
| v2.2.x          | v1.2.x        |
| v2.3.x          | v1.3.x        |
| v2.4.x – v2.7.x | v1.4.x        |
| v2.8.x 及之后   | v1.5.x 及之后 |

部分故障需要比上表中对应版本更新的 Chaosd 版本：

- `http-*` 故障需要 Chaosd v1.5.0 或更高版本。
- `file-*` 故障需要 Chaosd v1.6.0 或更高版本。
- Kafka 认证需要 Chaosd v1.4.0 或更高版本。
- 磁盘故障建议使用 Chaosd v1.4.0 或更高版本，该版本修复了 PhysicalMachineChaos 使用的磁盘攻击。

如果环境允许，推荐使用最新的稳定版 Chaosd。新版本包含问题修复，并保持 PhysicalMachineChaos 使用的 HTTP API 向后兼容。有关预编译包所需的 glibc 版本等运行环境要求，请参考 [运行环境](chaosd-overview.md#运行环境)。

各版本的变更详情，请参考 [Chaosd 发布说明](https://github.com/chaos-mesh/chaosd/releases)。

## 运行 Chaosd Server

在每台目标机器上[下载并部署 Chaosd](chaosd-overview.md#下载和部署)。Helm Chart 默认启用 Chaos Controller Manager 与 Chaosd 之间的双向 TLS（`controllerManager.chaosdSecurityMode: true`）。

### 启用双向 TLS 并启动 Chaosd

在目标机器上新建一个目录，进入该目录并生成私钥和证书签名请求（CSR）。将私钥 `chaosd.key` 留在目标机器上，只把 `chaosd.csr` 发给集群管理员。

```bash
umask 077
openssl req -new -newkey rsa:2048 -nodes -keyout chaosd.key -out chaosd.csr \
  -subj "/CN=chaosd.chaos-mesh.org"
```

集群管理员在可信的工作站上，使用 `chaos-mesh-chaosd-client-certs` Secret 中的 CA 证书和私钥签发服务端证书。请将两条 `kubectl` 命令中 `-n` 的值改为 Chaos Mesh 所在的命名空间。即使通过 IP 地址连接，Chaos Controller Manager 也会校验服务端证书中的 DNS 名称 `chaosd.chaos-mesh.org`。

```bash
kubectl -n chaos-mesh get secret chaos-mesh-chaosd-client-certs \
  -o go-template='{{index .data "ca.crt" | base64decode}}' > ca.crt

cat > chaosd.ext <<'EOF'
subjectAltName = DNS:chaosd.chaos-mesh.org
extendedKeyUsage = serverAuth
EOF

kubectl -n chaos-mesh get secret chaos-mesh-chaosd-client-certs \
  -o go-template='{{index .data "ca.key" | base64decode}}' |
  openssl x509 -req -in chaosd.csr -CA ca.crt -CAkey /dev/stdin \
    -CAcreateserial -days 365 -extfile chaosd.ext -out chaosd.crt
```

将 `ca.crt` 和 `chaosd.crt` 传回目标机器。不要将 CA 私钥或控制器的客户端凭据复制到目标机器上。在存放这两个证书和 `chaosd.key` 的目录中启动 Chaosd。

```bash
chaosd server --https-port 31768 --CA ca.crt --cert chaosd.crt --key chaosd.key
```

如果 Secret 中的 CA 发生变化，请使用新 CA 重新签发服务端证书，更新目标机器上的 CA 证书和服务端证书后重启 Chaosd。

:::caution

如果已关闭 `controllerManager.chaosdSecurityMode`，可以运行 `chaosd server --port 31767`，并使用以 `http://` 开头、端口为 `31767` 的地址。明文 HTTP 不提供身份验证或加密。

:::

### 注册物理机

如果通过 `PhysicalMachineChaos` 的 `spec.selector` 选择目标，请为每台目标机器创建一个 `PhysicalMachine` 资源。如果直接在 `spec.address` 中列出 Chaosd 的 URL，可以跳过此步骤。

将 `192.0.2.10` 替换为 Chaos Controller Manager 可以访问的 IP 地址或主机名。使用双向 TLS 时，请保留 `https://` 前缀。下例的命名空间和标签与本文后面的 YAML 实验示例中的选择器匹配。

```bash
kubectl apply -f - <<'EOF'
apiVersion: chaos-mesh.org/v1alpha1
kind: PhysicalMachine
metadata:
  name: physical-machine-a
  namespace: default
  labels:
    arch: amd64
spec:
  address: https://192.0.2.10:31768
EOF
```

## 使用 Dashboard 方式创建实验

1. 打开 Chaos Dashboard 面板，单击实验页面中的**新的实验**按钮创建实验：

   ![创建实验](./img/create-new-exp.png)

2. 在**实验类型**处选择**物理**，然后选择具体实验类型，例如**网络攻击**。然后选择具体的行为，最后再填写相应的配置：

   ![PhysicalMachineChaos 实验](./img/physicalmachinechaos-exp.png)

3. 填写实验信息，指定实验范围以及实验计划运行时间：

   ![实验信息](./img/physicalmachinechaos-exp-info.png)

4. 提交实验。

## 使用 YAML 方式创建实验

1. 将实验配置写入到文件 `physicalmachine.yaml` 中，写入内容的示例如下：

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: PhysicalMachineChaos
   metadata:
     name: physical-network-delay
     namespace: chaos-mesh
   spec:
     action: network-delay
     mode: one
     selector:
       namespaces:
         - default
       labelSelectors:
         'arch': 'amd64'
     network-delay:
       device: ens33
       ip-address: 140.82.112.3
       latency: 1000ms
     duration: '10m'
   ```

   该实验配置向指定物理机或虚拟机中的 Chaosd 服务发送 HTTP 请求，触发网络延迟实验。

2. 使用 `kubectl` 创建实验，命令如下：

   ```bash
   kubectl apply -f physicalmachine.yaml
   ```

### 配置说明

| 参数 | 类型 | 说明 | 默认值 | 是否必填 | 示例 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | string | 定义物理机故障的行为，可选值为 `stress-cpu`, `stress-mem`, `disk-read-payload`, `disk-write-payload`, `disk-fill`, `network-corrupt`, `network-duplicate`, `network-loss`, `network-delay`, `network-partition`, `network-dns`, `process`, `jvm-exception`, `jvm-gc`, `jvm-latency`, `jvm-return`, `jvm-stress`, `jvm-rule-data`, `clock`, `redis-expiration`, `redis-penetration`, `redis-cacheLimit`, `redis-restart`, `redis-stop`, `kafka-fill`, `kafka-flood`, `kafka-io` | 无 | 是 | `stress-cpu` |
| `address` | string 数组 | 指定 Chaosd 服务的 URL 列表。`address` 和 `selector` 必须且只能指定一项。 | [] | 否 | `["https://192.0.2.10:31768"]` |
| `selector` | struct | 指定注入故障的目标 PhysicalMachine，详情请参考[定义实验范围](define-chaos-experiment-scope.md)，`address` 与 `selector` 两者只能选择其中一项 | 无 | 否 |  |
| `mode` | string | 指定实验的运行方式，可选择的方式包括：`one`（表示随机选出一个符合条件的 PhysicalMachine）、`all`（表示选出所有符合条件的 PhysicalMachine）、`fixed`（表示选出指定数量且符合条件的 PhysicalMachine）、`fixed-percent`（表示选出占符合条件的 PhysicalMachine 中指定百分比的 PhysicalMachine）、`random-max-percent`（表示选出占符合条件的 PhysicalMachine 中不超过指定百分比的 PhysicalMachine） | 无 | 是 | `one` |
| `value` | string | 取决与 `mode` 的配置，为 `mode` 提供对应的参数。例如，当你将 `mode` 配置为 `fixed-percent` 时，`value` 用于指定 PhysicalMachine 的百分比 | 无 | 否 | `1` |
| `duration` | string | 指定实验的持续时间 | 无 | 是 | `30s` |

每种故障行为都有特定的配置。以下部分介绍各种故障类型以及对应的配置方法。

#### CPU 压力

模拟 CPU 压力场景，将 action 设置为 "stress-cpu"，对应的配置可参考[模拟 CPU 压力相关参数说明](simulate-heavy-stress-in-physical-nodes.md#模拟-cpu-压力相关参数说明)。

#### 内存压力

模拟内存压力场景，将 action 设置为 "stress-mem"，对应的配置可参考[模拟内存压力相关参数说明](simulate-heavy-stress-in-physical-nodes.md#模拟内存压力相关参数说明)。

#### 磁盘读负载

模拟磁盘读负载，将 action 设置为 "disk-read-payload"，对应的配置可参考[模拟磁盘读负载相关参数说明](simulate-disk-pressure-in-physical-nodes.md#模拟磁盘读负载相关参数说明)。

#### 磁盘写负载

模拟磁盘写负载，将 action 设置为 "disk-write-payload"，对应的配置可参考[模拟磁盘写负载相关参数说明](simulate-disk-pressure-in-physical-nodes.md#模拟磁盘写负载相关参数说明)。

#### 磁盘填充

模拟磁盘填充，将 action 设置为 "disk-fill"，对应的配置可参考[模拟磁盘填充相关参数说明](simulate-disk-pressure-in-physical-nodes.md#模拟磁盘填充相关参数说明)。

:::info[版本说明]

从 Chaos Mesh 2.8.8 开始，将 `disk-fill.fill-by-fallocate` 设置为 `true` 时使用 `fallocate`，设置为 `false` 或省略时使用 `dd`。

:::

#### 网络包错误

模拟网络包错误，将 action 设置为 "network-corrupt"，对应的配置可参考[模拟网络包错误相关参数说明](simulate-network-chaos-in-physical-nodes.md#模拟网络包错误相关参数说明)。

#### 网络包延迟

模拟网络包延迟，将 action 设置为 "network-delay"，对应的配置可参考[模拟网络包延迟相关参数说明](simulate-network-chaos-in-physical-nodes.md#模拟网络包延迟相关参数说明)。

#### 网络包重复

模拟网络包重复，将 action 设置为 "network-duplicate"，对应的配置可参考[模拟网络包重复相关参数说明](simulate-network-chaos-in-physical-nodes.md#模拟网络包重复相关参数说明)。

#### 网络包丢失

模拟网络包丢失，将 action 设置为 "network-loss"，对应的配置可参考[模拟网络包丢失相关参数说明](simulate-network-chaos-in-physical-nodes.md#模拟网络包丢失相关参数说明)。

#### 网络分区

模拟网络分区，将 action 设置为 "network-partition"，对应的配置可参考[模拟网络分区相关参数说明](simulate-network-chaos-in-physical-nodes.md#模拟网络分区相关参数说明)。

#### DNS 故障

模拟 DNS 故障，将 action 设置为 "network-dns"，对应的配置可参考 [模拟 DNS 故障相关参数说明](simulate-network-chaos-in-physical-nodes.md#模拟-dns-故障相关参数说明)。

#### 进程故障

模拟进程故障，将 action 设置为 "process"，对应的配置可参考[模拟杀死进程相关参数说明](simulate-process-chaos-in-physical-nodes.md#模拟杀死进程相关参数说明)。

#### JVM 应用抛出自定义异常

模拟 JVM 应用抛出自定义异常，将 action 设置为 "jvm-exception"，对应的配置可参考[模拟抛出自定义异常相关参数说明](simulate-jvm-application-chaos-in-physical-nodes.md#模拟抛出自定义异常相关参数说明)。

#### JVM 应用增加方法延迟

模拟 JVM 应用增加方法延迟，将 action 设置为 "jvm-latency"，对应的配置可参考[模拟增加方法延迟相关参数说明](simulate-jvm-application-chaos-in-physical-nodes.md#模拟增加方法延迟相关参数说明)。

#### JVM 应用修改方法返回值

模拟 JVM 应用修改方法返回值，将 action 设置为 "jvm-return"，对应的配置可参考[模拟修改方法返回值相关参数说明](simulate-jvm-application-chaos-in-physical-nodes.md#模拟修改方法返回值相关参数说明)。

#### JVM 应用触发垃圾回收

模拟 JVM 应用触发垃圾回收，将 action 设置为 "jvm-gc"，对应的配置可参考[模拟触发垃圾回收相关参数说明](simulate-jvm-application-chaos-in-physical-nodes.md#模拟触发垃圾回收相关参数说明)。

#### JVM 应用使用 Byteman 配置文件触发故障

JVM 应用使用 Byteman 配置触发故障，将 action 设置为 "jvm-rule-data"，对应的配置可参考[模拟设置 Byteman 配置文件触发故障相关参数说明](simulate-jvm-application-chaos-in-physical-nodes.md#模拟设置-byteman-配置文件触发故障相关参数说明)。

#### 时间偏移

模拟时间偏移故障，将 action 设置为 "clock"，对应的配置可参考[模拟时间故障相关参数说明](simulate-time-chaos-on-physical-nodes.md#模拟时间故障相关参数说明)。

#### Kafka 故障

将 `action` 设置为 `kafka-fill`、`kafka-flood` 或 `kafka-io`。配置和 YAML 示例请参考[模拟 Kafka 故障](simulate-kafka-chaos-on-physical-nodes.md)。

#### Redis 故障

将 `action` 设置为 `redis-expiration`、`redis-penetration`、`redis-cacheLimit`、`redis-restart` 或 `redis-stop`。故障参数请参考[模拟 Redis 故障](simulate-redis-chaos-on-physical-nodes.md#使用-chaos-mesh-创建实验)。
