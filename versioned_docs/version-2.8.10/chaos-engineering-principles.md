---
title: Principles of Chaos Engineering
---

Chaos engineering uses controlled experiments to test how well a system can withstand disruptions in production. Which aspects of the service should users be able to rely on during a disruption? Injecting a fault and observing the response lets you test that expectation.

Chaos Mesh controls which faults you introduce, where they take effect, and when to start recovery. To draw a conclusion from an experiment, you also need evidence of how the application behaved while the fault was active and after it ended.

## Define steady state

Steady state describes the range of behavior you consider normal under a given workload. Choose measurements that reflect what users experience. A useful definition specifies the acceptable range for each measurement and how long you need to observe it. This helps distinguish a meaningful change from normal variation.

Application monitoring provides a baseline for comparison. In a Chaos Mesh workflow, a [status check](status-check-in-workflow.md) node (`StatusCheck`) can query an application or monitoring endpoint and evaluate its response against criteria you define. The result tells you only about the behavior that the check covers.

## Form a testable hypothesis

A hypothesis predicts which aspects of steady state will hold when a particular disruption occurs. State the conditions under which the prediction applies and decide in advance what evidence would contradict it.

For a fair comparison, the workloads exposed to the fault and those serving as a control should differ as little as possible apart from the fault itself. Chaos Mesh [selectors](define-chaos-experiment-scope.md) help separate the targets. Shared dependencies can still carry the effects of the fault into the control group and make the result harder to interpret.

## Choose disruptions that reflect real conditions

Operational history and the system's dependencies help identify disruptions worth investigating. Give priority to events that are likely to occur or that could have serious consequences. Isolate the variable that matters to the hypothesis so that you can attribute a change in behavior to its cause.

Chaos Mesh supports [fault injection](basic-features.md#fault-injection) at the infrastructure, platform, and application layers. The layer matters because it determines which parts of the system experience the disruption and which recovery mechanisms can respond.

## Limit the blast radius

The blast radius includes the users and systems that a fault could affect, directly or indirectly. Start with the smallest scope that can test the hypothesis. Decide how much impact is acceptable, when to stop the experiment, and how to confirm recovery.

In Chaos Mesh, `selector` identifies eligible targets and `mode` determines how many of them receive the fault. For an ongoing fault, [`duration`](run-a-chaos-experiment.md) sets the point at which Chaos Mesh begins recovery.

A [workflow](create-chaos-mesh-workflow.md) can run a status check in parallel with fault injection. An unsuccessful check automatically aborts the workflow only if the check node has `abortWithStatusCheck` enabled. Even when the workflow stops early, the application may still need time to recover.

## Account for production conditions

Production traffic, resource usage, and dependencies can reveal behavior that is difficult to reproduce elsewhere. Evidence from a test environment is most useful when you understand how those conditions differ. Before experimenting in production, establish that you can detect unacceptable impact and stop the experiment in time.

Chaos Mesh uses [Kubernetes RBAC](manage-user-permissions.md) to control who can manage experiments. With [namespace filtering](configure-enabled-namespace.md) enabled, administrators can restrict fault injection to namespaces that explicitly allow it. These controls limit direct access to targets. The effects of a disruption can still cross namespace boundaries.

## Evaluate the evidence

First, establish whether the intended disruption reached the selected targets. The [experiment conditions and events](inspect-chaos-experiments.md) show what Chaos Mesh did. When `AllInjected` is `True`, Chaos Mesh has injected the fault into every selected target. Application metrics tell you whether the system maintained steady state. Without evidence that the fault took effect, unchanged application metrics tell you little about the hypothesis.

Compare application measurements during the disruption with the baseline and the control group. After Chaos Mesh removes the fault, check when the application returns to steady state. [Chaos Mesh events in Grafana](use-grafana-data-source.md) can help you relate changes in application behavior to the timing of the experiment.

If the result contradicts the hypothesis, investigate why the system behaved differently. A result consistent with it increases confidence only for the conditions you tested.

## Automate and repeat experiments

After addressing a weakness, repeat the experiment under comparable conditions to check whether the change had the intended effect. Keep the hypothesis and evaluation criteria with the experiment definition so that future runs answer the same question.

A [Schedule](define-scheduling-rules.md) determines when experiments run. A [Workflow](create-chaos-mesh-workflow.md) coordinates faults and checks within a run. You can also run experiments in a [continuous integration pipeline](integrate-chaos-mesh-into-github-actions.md) to check the same expectations as the software evolves.

## Further reading

The [Principles of Chaos Engineering](https://principlesofchaos.org/) describe the experimental method behind this guide. The [glossary](glossary.md) explains the terms used in Chaos Mesh.
