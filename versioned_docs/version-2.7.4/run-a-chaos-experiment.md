---
title: Run a Chaos Experiment
---

This document describes how to create, run, view, pause, update, and delete Chaos experiments in Chaos Mesh.

## Create Chaos experiments

You can create the following types of Chaos experiments in Chaos Mesh:

- One-time Chaos experiments: The smallest instance of Chaos experiments. Once a one-time experiment is created, Chaos Mesh immediately injects faults into the target test machine according to the experiment configurations. For an ongoing fault, Chaos Mesh starts recovery when the experiment reaches its configured deadline or when you pause or delete the experiment.
- Scheduled or cyclic Chaos experiments: Chaos experiments that can be run at a regular interval or cyclically. You need to define the scheduling rules for the experiment when creating this type of Chaos experiment.

:::info

For experiments that inject an ongoing fault, the optional `duration` field sets a deadline. Chaos Mesh calculates the deadline by adding `duration` to the experiment object's creation time.

Chaos Mesh uses the creation time to keep the behavior deterministic. Injecting a fault takes time, and the injection might fail at first and succeed after retries, so the time when the fault actually takes effect cannot be determined precisely. As a result, the actual effective time of the fault may be slightly shorter than the configured `duration`.

:::

### One-time Chaos experiments

To create a one-time Chaos experiment, you can use one of the following methods:

- Use Chaos Dashboard to create a new Chaos experiment, then click **Submit** to run the experiment. For more details, refer to the documentation of each specific Chaos experiment type.
- Use a YAML file to define the Chaos experiment, then create and run the experiment using `kubectl`. If you want to create and run a Chaos experiment in this way, take the following steps:

1. Create a new YAML file to define a Chaos experiment. Add configuration parameters in the file based on the type of Chaos experiment you want to create.

   Take a NetworkChaos experiment as an example. Save the following YAML text as `network-delay.yaml`.

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: NetworkChaos
   metadata:
     name: network-delay
   spec:
     action: delay # the specific chaos action to inject
     mode: one # the mode to run chaos action; supported modes are one/all/fixed/fixed-percent/random-max-percent
     selector: # pods where to inject chaos actions
       namespaces:
         - default
       labelSelectors:
         'app': 'example-app' # the label of the pod for chaos injection
     delay:
       latency: '10ms'
     duration: '12s'
   ```

   The above YAML example defines a network latency fault lasting for `12 seconds`, targeting applications with the `"app": "example-app"` tag under the `default` namespace. For more configuration information about the NetworkChaos experiment, refer to [Simulate network chaos](simulate-network-chaos-on-kubernetes.md).

   To keep the network delay in effect until you pause or delete the experiment, omit `spec.duration` from this YAML. Apply the `NetworkChaos` resource directly.

2. Execute the following command to create and run this Chaos experiment.

   ```sh
   kubectl apply -f network-delay.yaml
   ```

3. To view the running status of the Chaos experiment after it begins, use the following `kubectl describe` command to check the `status` or `event` of this experiment object.

   ```sh
   kubectl describe networkchaos network-delay
   ```

   For detailed steps to check the result of the Chaos experiment, refer to [Inspect Chaos experiments](inspect-chaos-experiments.md).

### Scheduled or cyclic Chaos experiments

Chaos Mesh offers the `Schedule` object to create scheduled Chaos experiments and cyclic Chaos experiments.

To create this type of Chaos experiments, take the following steps:

1. Create a new YAML file to define a Chaos experiment. You need to configure the `Schedule` parameter in the YAML file to define specific schedule rules for the experiment, and then configure other parameters according to the type of Chaos experiments you want to create.

   Take a scheduled NetworkChaos experiment as an example. Save the following YAML text as `schedule-delay-example.yaml`.

   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: Schedule
   metadata:
     name: schedule-delay-example
   spec:
     schedule: '5 * * * *'
     historyLimit: 2
     concurrencyPolicy: 'Allow'
     type: 'NetworkChaos'
     networkChaos:
       action: delay
       mode: one
       selector:
         namespaces:
           - default
         labelSelectors:
           'app': 'example-app'
       delay:
         latency: '10ms'
       duration: '12s'
   ```

   The above YAML example defines a network latency fault that can be automatically triggered at the fifth minute of each hour.For detailed introduction of scheduling rules, refer to [Define scheduling rules](define-scheduling-rules.md).

2. Execute the following command to create and run this Chaos experiment.

   ```sh
   kubectl apply -f schedule-delay-example.yaml
   ```

3. To view the running status of the Chaos experiment after it begins, use the following `kubectl describe` command to check the `status` or `event` of this experiment object.

   ```sh
   kubectl describe networkchaos schedule-delay-example
   ```

   For detailed steps to check the result of the Chaos experiment, refer to [Inspect Chaos experiments](inspect-chaos-experiments.md).

## Pause Chaos experiments

When you pause a running experiment, Chaos Mesh starts recovering the injected fault. Time spent paused counts toward `duration`, so the original deadline still applies. If you resume before the deadline, Chaos Mesh can inject the fault again within the remaining time. After the deadline, resuming the experiment leaves it stopped. If you omit `duration`, you can resume the experiment at any time while the object exists.

For example, create a `NetworkChaos` experiment with `duration: '60s'` and pause it 20 seconds after creation. If the controller processes the resume request at the 40-second mark, 20 seconds remain before the deadline. If it processes the request after the deadline, the experiment's desired phase stays stopped.

One-shot actions such as `pod-kill` and `container-kill` ignore both pause and `duration`.

### Pause or resume Chaos experiments using commands

For a running Chaos experiment, you can pause the experiment by setting a pause annotation to it using commands.

For example, you can use the following command to pause a Chaos experiment named `network-delay` in the default namespace:

```sh
kubectl annotate networkchaos network-delay experiment.chaos-mesh.org/pause=true
```

To resume the experiment, remove the pause annotation:

```sh
kubectl annotate networkchaos network-delay experiment.chaos-mesh.org/pause-
```

### Pause or resume Chaos experiments using Chaos Dashboard

If you want to pause or resume a Chaos experiment using Chaos Dashboard, find the Chaos experiment you want on the Dashboard and click the **Pause** button or the **Start** button.

![Pause experiment](img/pause.png)

![Restart experiment](img/restart.png)

## Update Chaos experiments

### Update Chaos experiments using commands

The `Spec` field of Chaos experiment is currently not allowed to be updated.

For more details, refer to the related [GitHub issue](https://github.com/chaos-mesh/chaos-mesh/issues/2227).

### Update Chaos experiments using Chaos Dashboard

The Chaos Dashboard doesn't support updating Chaos experiments at this time because the `Spec` field of Chaos experiments is not allowed to be updated.

## Delete Chaos experiments

### Delete Chaos experiments using commands

After a Chaos experiment finishes, you can delete the experiment using the following `kubectl delete` command. Once you delete the Chaos experiment, the injected fault will be restored immediately:

```sh
kubectl delete -f network-delay.yaml
# or delete the chaos object directly
kubectl delete networkchaos network-delay
```

If the delete operation is blocked because some fault behaviors of the target object cannot be restored, refer to [Clean up Chaos Experiments](clean-up-chaos-experiments.md) for the forced clean-up method.

### Delete Chaos experiments using Chaos Dashboard

If you want to delete a Chaos experiment on Chaos Dashboard and archive it to the experiment history, you can click the corresponding **Archive** button of the Chaos experiment.

![Archive experiment](img/archive.png)
