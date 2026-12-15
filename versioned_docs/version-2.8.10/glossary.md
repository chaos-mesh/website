---
title: Glossary
---

This glossary explains terms used in Chaos Mesh guides, experiment specifications, and status reports. Resource kinds, field names, and conditions appear as they do in the Kubernetes API.

## Chaos engineering

- **[Chaos engineering](chaos-engineering-principles.md)** uses controlled experiments to assess how a system behaves under disruption.
- **Steady state** describes normal service behavior under a given workload.
- A **baseline** is a set of measurements taken under known conditions for comparison.
- A **hypothesis** predicts how a disruption will affect observable system behavior. It specifies what evidence would contradict that prediction.
- A **chaos experiment** tests a hypothesis by introducing a disruption and observing the system's response. In Chaos Mesh, an experiment resource describes the fault to inject and the targets it should affect.
- **[Fault injection](basic-features.md#fault-injection)** is the act of introducing a controlled disruption into a system.
- The **blast radius** of a fault is the extent of its potential impact. It can include users and services that depend on the targets, even if Chaos Mesh never selects them directly.

## Components and tools

The [architecture overview](overview.md#architecture-overview) describes how the components work together.

- **Chaos Controller Manager** watches Chaos Mesh resources in the Kubernetes API and coordinates scheduling, fault injection, and recovery.
- **[Chaos Daemon](chaos-daemon-privileged-mode.md)** runs on Kubernetes nodes as a DaemonSet. It carries out node and workload operations requested by the controller manager.
- **[Chaos Dashboard](access-dashboard.md)** is the web interface for creating, managing, and observing experiments.
- **[Chaosd](chaosd-overview.md)** is a separate tool for injecting faults on Linux hosts. It provides a command-line interface and an HTTP API. For [physical machine experiments](simulate-physical-machine-chaos.md), the controller manager sends requests to a Chaosd server on the target host.

## Experiment configuration

### Fault type and action

The `kind` field identifies the experiment type. For experiment types that support multiple operations, `action` specifies which operation to perform.

### Target selection

For experiments that use [selectors](define-chaos-experiment-scope.md), Chaos Mesh first identifies eligible targets and then selects the targets for the experiment.

- **`selector`** defines which resources qualify.
- **`mode`** determines how many eligible targets to select and how to choose them.
- **`value`** supplies the count or percentage required by the selected mode. A percentage applies to the eligible targets.

### Duration

For a standalone experiment with an ongoing fault, `duration` sets the time from resource creation until Chaos Mesh starts recovery. Time spent injecting the fault counts toward this interval, so the fault may be active for less time than `duration` specifies. See [Run a Chaos Experiment](run-a-chaos-experiment.md).

## Scheduling and orchestration

- A [**`Schedule`**](define-scheduling-rules.md) creates experiments or workflows according to a time-based rule.
- A [**`Workflow`**](create-chaos-mesh-workflow.md) defines how experiments, checks, and other tasks run in relation to each other, including which steps run in sequence or in parallel.
- A **template** gives a workflow step a name and defines its type and configuration.
- A [**workflow node**](check-workflow-status.md) (`WorkflowNode`) represents one execution of a template. Its status records the progress of that execution.
- **`deadline`** limits how long a workflow node can run. For experiments within a workflow, the template’s `deadline` takes the place of the standalone experiment’s `duration`.
- A [**status check**](status-check-in-workflow.md) (`StatusCheck`) evaluates HTTP responses against configured criteria. In a workflow, setting `abortWithStatusCheck` to `true` allows an unsuccessful check to abort the workflow.

## Experiment status

Chaos Dashboard summarizes the progress of an experiment. The `status.conditions` field on the experiment resource provides more detail about target selection, injection, and recovery. See [Inspect Results of Chaos Experiments](inspect-chaos-experiments.md).

### Dashboard status

- **Injecting** means Chaos Mesh is selecting targets or waiting for injection to complete.
- **Running** means the experiment is active and Chaos Mesh has injected the fault into all selected targets.
- **Paused** means the experiment is suspended. Chaos Mesh starts removing ongoing faults when you pause the experiment.
- **Finished** means an ongoing fault has reached its time limit and recovery has completed, or a one-shot action has completed on all targets.

### Resource conditions

Each condition describes a separate aspect of the experiment. When a condition is `True`, it has the following meaning.

- **`Selected`** — Chaos Mesh has recorded the selected targets.
- **`AllInjected`** — Chaos Mesh has marked every target as injected.
- **`AllRecovered`** — Chaos Mesh has marked every target as `Not Injected`. This can also be true before injection begins.
- **`Paused`** — The experiment is marked as paused. Recovery may still be in progress.

The application can take longer to recover than it takes Chaos Mesh to remove a fault. To confirm application recovery, compare the application’s own measurements with its steady state.
