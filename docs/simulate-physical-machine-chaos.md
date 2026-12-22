---
title: Simulate Faults on Physical Machines
---

This document describes how to create PhysicalMachineChaos (physical machine chaos) experiments in Chaos Mesh to simulate the faults of network, disk, pressure, JVM, time, and others in physical or virtual machines.

## Introduction to PhysicalMachineChaos

Starting with Chaos Mesh 2.8.10, security mode requires physical machine operators to have cluster-wide `use` permission on `physicalmachinechaos` in the `chaos-mesh.org` API group. See [Manage User Permissions](./manage-user-permissions.md). If you manage RBAC yourself, grant the controller cluster-wide `use` on both `physicalmachinechaos` and `workflownodes` in that group.

You can use PhysicalMachineChaos to simulate the faults of network, disk, pressure, JVM, time, and others in physical or virtual machines. Before using PhysicalMachineChaos provided by Chaos Mesh, you need to deploy Chaosd in your physical or virtual machines. Chaosd is released separately from Chaos Mesh. The following table lists the corresponding Chaosd version for each Chaos Mesh minor version:

| Chaos Mesh version | Chaosd version                             |
| :----------------- | :----------------------------------------- |
| v2.1.x             | v1.1.x                                     |
| v2.2.x             | v1.2.x                                     |
| v2.3.x             | v1.3.x                                     |
| v2.4.x – v2.7.x    | v1.4.x                                     |
| v2.8.x             | v1.5.x baseline. See the exceptions below. |

Some faults require a newer Chaosd version than the corresponding version in the table above:

- `http-*` faults require Chaosd v1.5.0 or later.
- `file-*` faults require Chaosd v1.6.0 or later.
- Kafka authentication requires Chaosd v1.4.0 or later.
- Disk faults are recommended to use Chaosd v1.4.0 or later, which fixes disk attacks used by PhysicalMachineChaos.

:::warning

Use Chaosd v1.7.1 with the parameters documented here. Before upgrading, recover experiments that depend on older settings, update saved manifests and templates, and install the new CRDs before upgrading the controllers. When upgrading Chaosd from v1.6.0, recover all active network experiments first.

:::

Check the [runtime requirements](chaosd-overview.md#operating-environment) for prebuilt Chaosd archives.

For version-specific changes, see [Chaosd releases](https://github.com/chaos-mesh/chaosd/releases).

## Deploy Chaosd server

[Install Chaosd](chaosd-overview.md#download-and-deploy) on each target machine. By default, the Helm chart enables mutual TLS between the controller manager and Chaosd (`controllerManager.chaosdSecurityMode: true`).

### Start Chaosd with mutual TLS

On the target machine, generate a private key and a certificate signing request (CSR) in a new directory. Keep `chaosd.key` on this machine and send only `chaosd.csr` to the cluster administrator.

```bash
umask 077
openssl req -new -newkey rsa:2048 -nodes -keyout chaosd.key -out chaosd.csr \
  -subj "/CN=chaosd.chaos-mesh.org"
```

On a trusted workstation, the cluster administrator signs the CSR using the certificate authority (CA) from the `chaos-mesh-chaosd-client-certs` Secret. In both `kubectl` commands, set `-n` to the namespace where Chaos Mesh is installed. The controller manager verifies the DNS name `chaosd.chaos-mesh.org` in the server certificate, even when it connects to an IP address.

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

Copy `ca.crt` and `chaosd.crt` back to the target machine. Do not copy the CA private key or the controller's client credentials to the machine. Start Chaosd from the directory containing these certificates and `chaosd.key`.

```bash
chaosd server --https-port 31768 --CA ca.crt --cert chaosd.crt --key chaosd.key
```

If the CA in the Secret changes, sign a new server certificate with the new CA and restart Chaosd with the updated certificates.

:::caution

If `controllerManager.chaosdSecurityMode` is set to `false`, you can run `chaosd server --port 31767` and use an `http://` address with port `31767`. Plain HTTP provides no authentication or encryption.

:::

### Register a physical machine

If you use `spec.selector` in a `PhysicalMachineChaos` experiment, create a `PhysicalMachine` resource for each target. Skip this step if you list Chaosd URLs directly in `spec.address`.

Replace `192.0.2.10` with an IP address or hostname that the controller manager can reach. For mutual TLS, include `https://` in the URL. The namespace and label below match the selector in the YAML experiment later on this page.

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

## Create experiments using Chaos Dashboard

1. Open Chaos Dashboard, and click **NEW EXPERIMENT** on the page to create a new experiment:

   ![create a new experiment](./img/create-new-exp.png)

2. Click **PHYSIC** in **Experiment Type** and choose a specific type of the experiment, such as **NETWORK ATTACK**. Then, choose a specific behavior and fill out the corresponding configurations:

   ![PhysicalMachineChaos experiment](./img/physicalmachinechaos-exp.png)

3. Fill out the experiment information to specify the range and the planned duration of the experiment:

   ![PhysicalMachineChaos experiment information](./img/physicalmachinechaos-exp-info.png)

4. Submit the experiment.

## Create experiments using a YAML file

1. Write the experimental configurations to the "physicalmachine.yaml" file. For example:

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

   The experimental configurations above send HTTP requests to Chaosd service in the specified physical machines or virtual machines to trigger network latency experiments.

2. Create the experiment using `kubectl`. The command is as follows:

   ```bash
   kubectl apply -f physicalmachine.yaml
   ```

### Configuration description

| Configuration item | Type | Description | Default value | Required | Example |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `action` | string | Select an action from the table below and put its settings in the matching block. | None | Yes | `stress-cpu` |
| `address` | string array | Lists the Chaosd server URLs. Specify exactly one of `address` and `selector`. | [] | No | `["https://192.0.2.10:31768"]` |
| `selector` | struct | Specifies the target PhysicalMachine. For details, refer to [Define the experiment scope](define-chaos-experiment-scope.md), only one of `address` or `selector` could be specified | None | No |  |
| `mode` | string | Specifies the mode of the experiment. The mode options include `one` (selecting a random PhysicalMachine), `all` (selecting all eligible PhysicalMachines), `fixed` (selecting a specified number of eligible PhysicalMachines), `fixed-percent` (selecting a specified percentage of PhysicalMachines from the eligible PhysicalMachines), and `random-max-percent` (selecting the maximum percentage of PhysicalMachines from the eligible PhysicalMachines). | None | Yes | `one` |
| `value` | string | Number of machines for `fixed`, or percentage for `fixed-percent` and `random-max-percent`. | None | For fixed and percentage modes | `1` |
| `duration` | string | Optional experiment duration. If specified, it must be positive. | None | No | `30s` |

Omit `spec.uid` to generate a UUID. A standalone experiment accepts an explicit UUID. [Schedules](define-scheduling-rules.md) and [Workflow](create-chaos-mesh-workflow.md) templates must omit it so that every run gets a new UUID.

For example, set `spec.action` to `network-delay` and configure `spec.network-delay`. The list describes CRD fields. Check the target Chaosd version before using an action. The linked Chaosd guides describe direct CLI and HTTP calls.

| Fault type | CRD actions |
| :-- | :-- |
| Stress | `stress-cpu`, `stress-mem` |
| Disk | `disk-read-payload`, `disk-write-payload`, `disk-fill` |
| Network | `network-corrupt`, `network-duplicate`, `network-loss`, `network-delay`, `network-partition`, `network-dns`, `network-bandwidth`, `network-down`, `network-flood` |
| Process and time | `process`, `clock` |
| JVM | `jvm-exception`, `jvm-gc`, `jvm-latency`, `jvm-return`, `jvm-stress`, `jvm-rule-data`, `jvm-mysql` |
| Redis | `redis-expiration`, `redis-penetration`, `redis-cacheLimit`, `redis-restart`, `redis-stop` |
| Kafka | `kafka-fill`, `kafka-flood`, `kafka-io` |
| File | `file-create`, `file-modify`, `file-delete`, `file-rename`, `file-append`, `file-replace` |
| HTTP | `http-abort`, `http-delay`, `http-config`, `http-request` |
| Virtual machine and custom commands | `vm`, `user_defined` |

#### CPU stress

To simulate a CPU stress scenario, you need to set the action to "stress-cpu". For the corresponding configurations, refer to [Parameters for simulating CPU stress](simulate-heavy-stress-in-physical-nodes.md#parameters-for-simulating-cpu-stress).

Set `stress-cpu.load` to an integer from `1` to `100` and specify a nonzero `stress-cpu.workers`. Use `stress-cpu.options` for additional `stress-ng` arguments.

#### Memory stress

To simulate a memory stress scenario, you need to set the action to "stress-mem". For the corresponding configurations, refer to [Parameters for simulating memory stress](simulate-heavy-stress-in-physical-nodes.md#parameters-for-simulating-memory-stress).

Specify a fixed total `size` such as `100MiB`. Percentages are invalid. Split it across `workers` (default `1`) and set `time` to control how long allocation takes (default `0s`). Use a positive integer for `workers` and allow at least one byte per worker. Use a non-negative duration for `time`. Remove nonempty `options` when migrating.

Example `spec` fragment

```yaml
action: stress-mem
stress-mem:
  size: 100MiB
  workers: 2
  time: 5s
```

#### Disk read load

To simulate a disk read load scenario, you need to set the action to "disk-read-payload". For the corresponding configurations, refer to [Parameters for simulating disk read load](simulate-disk-pressure-in-physical-nodes.md#parameters-for-simulating-disk-read-load).

In the CRD, specify both `size` and `payload-process-num` (`1` to `255`).

#### Disk write load

To simulate a disk write load scenario, you need to set the action to "disk-write-payload". For the corresponding configurations, refer to [Parameters for simulating disk write load](simulate-disk-pressure-in-physical-nodes.md#parameters-for-simulating-disk-write-load).

In the CRD, specify both `size` and `payload-process-num` (`1` to `255`).

#### Disk fill

To simulate a disk fill scenario, you need to set the action to "disk-fill". For the corresponding configurations, refer to [Parameters for simulating disk fill](simulate-disk-pressure-in-physical-nodes.md#parameters-for-simulating-disk-fill).

Set `disk-fill.size` to a positive size. The CRD does not accept `disk-fill.percent`.

:::info[Version support]

In Chaos Mesh 2.8.8 and later, set `disk-fill.fill-by-fallocate` to `true` to use `fallocate`. Set it to `false` or omit it to use `dd`.

:::

#### Network corruption

To simulate a network corruption scenario, you need to set the action to "network-corrupt". For the corresponding configurations, refer to [Parameters for simulating network corruption](simulate-network-chaos-in-physical-nodes.md#parameters-for-simulating-network-corruption).

#### Network latency

To simulate a network latency scenario, you need to set the action to "network-delay". For the corresponding configurations, refer to [Parameters for simulating network latency](simulate-network-chaos-in-physical-nodes.md#parameters-for-simulating-network-latency).

#### Network duplication

To simulate a network duplication scenario, you need to set the action to "network-duplicate". For the corresponding configurations, refer to [Parameters for simulating network duplication](simulate-network-chaos-in-physical-nodes.md#parameters-for-simulating-network-duplication).

#### Network loss

To simulate a network loss scenario, you need to set the action to "network-loss". For the corresponding configurations, refer to [Parameters for simulating network loss](simulate-network-chaos-in-physical-nodes.md#parameters-for-simulating-network-loss).

#### Network partition

To simulate a network partition scenario, you need to set the action to "network-partition". For the corresponding configurations, refer to [Parameters for simulating network partition](simulate-network-chaos-in-physical-nodes.md#parameters-for-simulating-network-partition).

Specify `device` and at least one of `ip-address` and `hostname`. Set `direction` to `to`, `from`, or `both`.

#### Network down and network flood

Set a positive `duration` in the action block. The top-level `spec.duration` controls the experiment lifecycle separately.

- For `network-down`, specify the interface in `device`, for example `eth0`.
- For `network-flood`, set `duration` to at least `10ms`. Specify one destination IP in `ip-address`, a string `port` from `"1"` to `"65535"` (for example, `port: "5001"`), and a positive `rate` such as `10M`. To use multiple streams, set `parallel` to a positive integer. It defaults to `1`.

#### DNS fault

To simulate a DNS fault scenario, you need to set the action to "network-dns". For the corresponding configurations, refer to [Parameters for simulating DNS fault](simulate-network-chaos-in-physical-nodes.md#parameters-for-simulating-dns-fault).

#### Process fault

To simulate a process fault scenario, you need to set the action to "process". For the corresponding configurations, refer to [Parameters for killing a process](simulate-process-chaos-in-physical-nodes.md#parameters-for-killing-a-process).

Specify `process` and a positive `signal`. Use `recoverCmd` for recovery unless you pause the process with `SIGSTOP`.

#### Throw custom exceptions for JVM applications

To simulate a scenario that JVM applications throw custom exceptions, you need to set the action to "jvm-exception". For the corresponding configurations, refer to [Parameters for throwing custom exceptions](simulate-jvm-application-chaos-in-physical-nodes.md#parameters-for-throwing-custom-exceptions).

#### Increase method latency for JVM applications

To simulate a scenario that JVM applications increase method latency, you need to set the action to "jvm-latency". For the corresponding configurations, refer to [Parameters for increasing method latency](simulate-jvm-application-chaos-in-physical-nodes.md#parameters-for-increasing-method-latency).

Set `jvm-latency.latency` to a positive integer in milliseconds.

#### Modify return values of methods for JVM applications

To simulate a scenario that JVM applications modify return values of methods, you need to set the action to "jvm-return". For the corresponding configurations, refer to [Parameters for modifying return values of a method](simulate-jvm-application-chaos-in-physical-nodes.md#parameters-for-modifying-return-values-of-a-method).

For a `void` method, omit `jvm-return.value`.

#### Trigger garbage collection for JVM applications

To simulate a scenario that JVM applications trigger garbage collection, you need to set the action to "jvm-gc". For the corresponding configurations, refer to [Parameters for triggering garbage collection](simulate-jvm-application-chaos-in-physical-nodes.md#parameters-for-triggering-garbage-collection).

#### Trigger faults using Byteman configuration files for JVM applications

To simulate a scenario that JVM applications trigger faults using Byteman configuration files, you need to set the action to "jvm-rule-data". For the corresponding configurations, refer to [Parameters for triggering faults by setting Byteman configuration files](simulate-jvm-application-chaos-in-physical-nodes.md#parameters-for-triggering-faults-by-setting-byteman-configuration-files).

#### MySQL faults in JVM applications

For `jvm-mysql`, use `mysqlConnectorVersion` (`"5"` or `"8"`) and optionally `sqlType` in the CRD. The controller converts them to `mysql-connector-version` and `sql-type` for Chaosd.

#### Time offset

To simulate a time offset scenario, you need to set the action to "clock". For the corresponding configurations, refer to [Parameters for simulating time faults](simulate-time-chaos-on-physical-nodes.md#parameters-for-simulating-time-faults).

#### Kafka faults

Set `action` to `kafka-fill`, `kafka-flood`, or `kafka-io`. For configuration and a YAML example, see [Simulate Kafka faults](simulate-kafka-chaos-on-physical-nodes.md).

#### Redis faults

Set `action` to `redis-expiration`, `redis-penetration`, `redis-cacheLimit`, `redis-restart`, or `redis-stop`. For the fault parameters, refer to [Simulate Redis faults](simulate-redis-chaos-on-physical-nodes.md#create-experiments-using-chaos-mesh).

The controller preserves `flushConfig: false` for `redis-stop` and `redis-restart`.
