---
id: define-workflow-scheduling-rules
title: Schedule a Workflow
---

To run an entire workflow on a schedule, create a `Schedule` with `spec.type` set to `Workflow`. Each run creates a new `Workflow` in the same namespace as the `Schedule`.

If you only need to repeat one experiment within a workflow, use a [`Schedule` node](create-chaos-mesh-workflow.md#create-a-workflow-using-a-yaml-file-and-kubectl) in that workflow.

## Create a schedule

Save the following manifest as `workflow-schedule.yaml`. It starts a workflow every 30 seconds. The workflow has a single `Suspend` node that waits for 5 seconds and then finishes without injecting a fault.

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

To use your own workflow, copy the contents of its `spec` directly into `spec.workflow`, including `entry` and `templates`. The `entry` value must match a template name. The schedule stores its own copy of the workflow definition, so update the `Schedule` when you want to change future runs.

- `schedule` sets the start times for the entire workflow. For cron expressions and intervals, see [Define Scheduling Rules](define-scheduling-rules.md).
- `concurrencyPolicy: Forbid` prevents a new run from starting while the previous run is active. Set it to `Allow` to permit overlapping runs.
- `historyLimit: 3` keeps the three most recent runs, including active runs. Chaos Mesh skips older runs that are still active when it cleans up the history.

Create the schedule with `kubectl`.

```shell
kubectl apply -f workflow-schedule.yaml
```

## Verify the runs

Wait about 30 seconds for the first run, then list the workflows created by this schedule.

```shell
kubectl get workflows.chaos-mesh.org -n default -l managed-by=periodic-workflow
```

Run the command again after another 30 seconds. You should see a second workflow with a different name. To inspect an individual run, see [Check Workflow Status](check-workflow-status.md).

If no workflow appears, check the schedule's events. Each `Spawned` event shows the name of a newly created workflow.

```shell
kubectl describe schedules.chaos-mesh.org periodic-workflow -n default
```

## Stop scheduling runs

[Pause the schedule](define-scheduling-rules.md#pause-the-scheduled-task) to prevent new runs while letting active workflows finish. A `NotSupported` warning in the schedule's events means that the schedule cannot pause workflows that have already started.

When you finish testing, delete the example schedule.

```shell
kubectl delete -f workflow-schedule.yaml
```
