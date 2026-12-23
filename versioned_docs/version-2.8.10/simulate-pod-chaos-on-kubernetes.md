---
title: Simulate Pod Faults
---

This document describes how to use Chaos Mesh to inject faults into Kubernetes Pods to simulate Pod or container faults. Chaos Dashboard and YAML files are provided to create PodChaos experiments.

## PodChaos introduction

PodChaos is a fault type in Chaos Mesh. By creating a PodChaos experiment, you can simulate fault scenarios of the specified Pods or containers. Currently, PodChaos supports the following fault types:

- **Pod Failure**: injects fault into a specified Pod to make the Pod unavailable for a period of time.
- **Pod Kill**: kills a specified Pod. To ensure that the Pod can be successfully restarted, you need to configure ReplicaSet or similar mechanisms.
- **Container Kill**: kills the specified container in the target Pod.

## Usage restrictions

Chaos Mesh can inject PodChaos into any Pod, no matter whether the Pod is bound to Deployment, StatefulSet, DaemonSet, or other controllers. However, when you inject PodChaos into an independent Pod, some different situations might occur. For example, when you inject "pod-kill" chaos into an independent Pod, Chaos Mesh cannot guarantee that the application recovers from its failure.

## Notes

Before creating PodChaos experiments, ensure the following:

- There is no Control Manager of Chaos Mesh running on the target Pod.
- If the fault type is Pod Kill, ReplicaSet or a similar mechanism is configured to ensure that Pod can restart automatically.

## Create Experiments Using Chaos Dashboard

:::info

Before create experiments using Chaos Dashboard, ensure the following:

- Chaos Dashboard is installed.
- If Chaos Dashboard is already installed, you can run `kubectl port-forward` to access Chaos Dashboard: `kubectl port-forward -n chaos-mesh svc/chaos-dashboard 2333:2333`. Then you can enter [`http://localhost:2333`](http://localhost:2333) to access Chaos Dashboard.

:::

1. Open Chaos Dashboard, and click **NEW EXPERIMENT** on the page to create a new experiment.

   ![Create a New Experiment](./img/create-new-exp.png)

2. In the **Choose a Target** area, choose **POD FAULT** and select a specific behavior, such as **POD FAILURE**.

3. Fill out the experiment information, and specify the experiment scope and the scheduled experiment duration.

4. Submit the experiment information.

## Create experiments using YAML configuration files

### pod-failure example

1. Write the experiment configuration to the `pod-failure.yaml` file:

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: PodChaos
   metadata:
     name: pod-failure-example
     namespace: chaos-mesh
   spec:
     action: pod-failure
     mode: one
     duration: '30s'
     selector:
       labelSelectors:
         'app.kubernetes.io/component': 'tikv'
   ```

   Based on this example, Chaos Mesh injects `pod-failure` into the specified Pod and makes the Pod unavailable for 30 seconds.

   To keep the fault active until you pause or delete the experiment, omit `spec.duration` and create the `PodChaos` directly.

2. After the configuration file is prepared, use `kubectl` to create an experiment:

   ```bash
   kubectl apply -f ./pod-failure.yaml
   ```

### pod-kill example

1. Write the experiment configuration to the `pod-kill.yaml` file:

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: PodChaos
   metadata:
     name: pod-kill-example
     namespace: chaos-mesh
   spec:
     action: pod-kill
     mode: one
     selector:
       namespaces:
         - tidb-cluster-demo
       labelSelectors:
         'app.kubernetes.io/component': 'tikv'
   ```

   Based on this example, Chaos Mesh injects `pod-kill` into the specified Pod and kills the Pod once.

2. After the configuration file is prepared, use `kubectl` to create an experiment:

   ```bash
   kubectl apply -f ./pod-kill.yaml
   ```

### container-kill example

1. Write the experiment configuration to the `container-kill.yaml` file:

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: PodChaos
   metadata:
     name: container-kill-example
     namespace: chaos-mesh
   spec:
     action: container-kill
     mode: one
     containerNames: ['prometheus']
     selector:
       labelSelectors:
         'app.kubernetes.io/component': 'monitor'
   ```

   Based on this example, Chaos Mesh injects `container-kill` into the specified container and kills the container once.

2. After the configuration file is prepared, use `kubectl` to create an experiment:

   ```bash
   kubectl apply -f ./container-kill.yaml
   ```

In Chaos Mesh 2.8.9 and later, you can also target a restartable init container (a native sidecar). Set `spec.action` to `container-kill` and list the init container by name in `spec.containerNames`. The container must have `restartPolicy: Always` in the Pod's `spec.initContainers`.

### Field description

The following table describes the fields in the YAML configuration file.

| Parameter | Type | Description | Default value | Required | Example |
| --- | --- | --- | --- | --- | --- |
| action | string | Specifies the fault type to inject. The supported types include `pod-failure`, `pod-kill`, and `container-kill`. | None | Yes | `pod-kill` |
| mode | string | Specifies the mode of the experiment. The mode options include `one` (selecting a random Pod), `all` (selecting all eligible Pods), `fixed` (selecting a specified number of eligible Pods), `fixed-percent` (selecting a specified percentage of Pods from the eligible Pods), and `random-max-percent` (selecting the maximum percentage of Pods from the eligible Pods). | None | Yes | `one` |
| value | string | Provides parameters for the `mode` configuration, depending on `mode`. For example, when `mode` is set to `fixed-percent`, `value` specifies the percentage of Pods. | None | No | 1 |
| selector | struct | Specifies the target Pod. For details, refer to [Define the experiment scope](./define-chaos-experiment-scope.md). | None | Yes |  |
| containerNames | []string | When you configure `action` to `container-kill`, this configuration is mandatory to specify the target container name for injecting faults. | None | For `container-kill` | ['prometheus'] |
| gracePeriod | int64 | When you configure `action` to `pod-kill`, you can specify the grace period before the Pod is deleted. | 0 | No | 0 |
| duration | string | Sets the time limit for a `pod-failure` experiment. | None | No | 30s |

## Notes on the "Pod Failure" Chaos Experiment

TL;DR: There are several suggestions for using "Pod Failure" chaos experiment:

- Change to an available "pause image" if you are operating an air-gapped Kubernetes cluster.
- Set up `livenessProbe` and `readinessProbe` for containers.

The "Pod Failure" Chaos experiment changes the `image` of each container in the target Pod to the "pause image", a special image that does not perform any operations. We use `gcr.io/google-containers/pause:latest` as the default "pause image", and you can change it to any other image in helm values `controllerManager.podChaos.podFailure.pauseImage`.

Downloading the "pause image" consumes time, and that duration is counted into the experiment duration. You might find that the "actual effective duration" is shorter than the configured duration. That is another reason why it is recommended to set up an available "pause image".

Another ambiguous point is that the "pause image" works "properly well" in containers without a configured `command`. If a container is created without `command`, `livenessProbe`, and `readinessProbe`, it is inspected as `Running` and `Ready` even after it has been changed to the "pause image", even though it no longer provides normal functionality. Therefore, it is recommended to set up `livenessProbe` and `readinessProbe` for containers.
