---
title: Simulate Stress Scenarios
---

## StressChaos Introduction

Chaos Mesh provides StressChaos experiments to simulate stress scenarios inside containers. This document describes how to create StressChaos experiments and how to prepare the corresponding configuration file.

You can create experiments using either Chaos Dashboard or the YAML configuration files.

## Create experiments using Chaos Dashboard

1. Open Chaos Dashboard, and click **NEW EXPERIMENT** on the page to create a new experiment:

   ![Create Experiment](./img/create-new-exp.png)

2. In the **Choose a Target** area, choose **STRESS TEST** and fill out the experiment information. For specific configuration fields, refer to the description in [Configuration Description](#field-description).

   To pass arguments directly to `stress-ng`, expand **More Options** and enter them in **Options of stress-ng**, for example `--cpu 2 --cpu-load 50`. You can leave the CPU and memory worker counts unset.

   ![StressChaos Experiment](./img/stresschaos-exp.png)

3. Fill out the experiment information, and specify the experiment scope and the scheduled experiment duration:

   ![Experiment Information](./img/exp-info.png)

4. Submit the experiment information.

## Create experiments using the YAML file

1. Write the experiment configuration to the YAML configuration file. In the following example, the `memory-stress.yaml` file is used.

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

   In the selected container, four workers each allocate 64 MB and hold the memory until the experiment ends.

2. After the configuration file is prepared, use `kubectl` to create an experiment:

   ```bash
   kubectl apply -f memory-stress.yaml
   ```

Use `stressors` when possible. For additional `stress-ng` options, you can use the experimental `stressngStressors` field on its own. This example runs two CPU workers for 30 seconds at a target load of 50% each.

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: cpu-stress-example
  namespace: chaos-mesh
spec:
  mode: one
  selector:
    labelSelectors:
      app: app1
  duration: '30s'
  stressngStressors: '--cpu 2 --cpu-load 50'
```

### Field description

The fields in the YAML configuration file are described in the following table:

| Parameter | Type | Description | Default value | Required | Example |
| --- | --- | --- | --- | --- | --- |
| duration | string | Specifies the duration of the experiment. | None | No | `30s` |
| stressors | [Stressors](#stressors) | Configure `cpu`, `memory`, or both. | None | If `stressngStressors` is empty |  |
| stressngStressors | string | Raw arguments for `stress-ng`, separated by whitespace. | None | If `stressors` is omitted | `--cpu 2 --cpu-load 50` |
| mode | string | Specifies the mode of the experiment. The mode options include `one` (selecting a random Pod), `all` (selecting all eligible Pods), `fixed` (selecting a specified number of eligible Pods), `fixed-percent` (selecting a specified percentage of Pods from the eligible Pods), and `random-max-percent` (selecting the maximum percentage of Pods from the eligible Pods). | None | Yes | `one` |
| value | string | Provides a parameter for the `mode` configuration, depending on `mode`. For example, when `mode` is set to `fixed-percent`, `value` specifies the percentage of Pods. | None | No | 1 |
| containerNames | []string | Specifies the name of the container into which the fault is injected. | None | No | `["nginx"]` |
| selector | struct | Specifies the target Pod. For details, refer to [Define the Scope of Chaos Experiments](./define-chaos-experiment-scope.md). | None | Yes |  |

Chaos Mesh treats an empty or whitespace-only `stressngStressors` value as unset. Otherwise, `stressngStressors` overrides both the CPU and memory settings in `stressors`.

:::warning

Before upgrading, check existing Schedule and Workflow templates. Earlier versions could ignore `stressngStressors`. After the upgrade, those arguments take effect on the next run. Remove `stressngStressors` if you want to use only `stressors`.

:::

#### Stressors

| Parameter | Type                              | Description                 | Default value | Required | Example |
| --------- | --------------------------------- | --------------------------- | ------------- | -------- | ------- |
| memory    | [MemoryStressor](#memorystressor) | Specifies the memory stress | None          | No       |         |
| cpu       | [CPUStressor](#cpustressor)       | Specifies the CPU stress    | None          | No       |         |

##### MemoryStressor

| Parameter | Type | Description | Default value | Required | Example |
| --- | --- | --- | --- | --- | --- |
| workers | int | Number of workers that allocate memory. |  | Yes | `4` |
| size | string | Total memory to allocate across all workers. Use a positive size without spaces, or an integer from `1%` to `100%` of the total system memory reported to memStress. This can exceed the container memory limit. |  | Yes, unless you set `--size` in `options` | `256MB` or `25%` |
| time | string | Available in Chaos Mesh 2.8.9 and later. Time to grow memory usage linearly to `size`. The workers then hold that memory until the experiment ends. | Allocate immediately | No | `10s` |
| options | string array | Extra memStress arguments. An argument in `options` takes precedence over the corresponding field. |  | No | `["--time", "10s"]` |
| oomScoreAdj | int | Adjusts how likely the Linux out-of-memory killer is to select memStress. Use a value between `-1000` and `1000`. Higher values make memStress more likely to be killed. | `0` uses the inherited adjustment | No | `-1000` |

:::info

Chaos Mesh uses [memStress](https://github.com/chaos-mesh/memStress) for `stressors.memory`. If you specify memory stress through `stressngStressors`, Chaos Mesh runs `stress-ng` instead.

:::

##### CPUStressor

| Parameter | Type | Description | Default value | Required | Example |
| --- | --- | --- | --- | --- | --- |
| workers | int | Specifies the number of threads that apply CPU stress |  | Yes | `1` |
| load | int | Specifies the percentage of CPU occupied. `0` means that no additional CPU is added, and `100` refers to full load. The final sum of CPU load is `workers * load`. |  | No | `50` |
