---
title: Integrate Chaos Mesh with JMeter
---

This document describes how to run an [Apache JMeter](https://jmeter.apache.org/) load test while Chaos Mesh injects faults, so you can measure how a service behaves under load during a disruption.

A load test on its own shows how much traffic a service can handle under normal conditions. It does not show whether the service keeps its latency and error-rate targets when something breaks. Combining JMeter with Chaos Mesh answers that question: you generate steady load, inject a fault, and compare the service's behavior before, during, and after the fault. This is the steady-state hypothesis described in [Principles of Chaos Engineering](chaos-engineering-principles.md), measured with a load-testing tool.

The workflow is:

1. Deploy a sample HTTP application.
2. Generate steady load with JMeter and record a baseline.
3. Inject a fault with Chaos Mesh while the load runs.
4. Compare latency and error rate before, during, and after the fault.

:::info

Before you start, make sure you have:

- A Kubernetes cluster with Chaos Mesh installed. See [Installation using Helm](production-installation-using-helm.mdx).
- [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi) 5.x, which requires Java 8 or later.
- `kubectl` configured to access the cluster.

If your cluster enables [namespace filtering](configure-enabled-namespace.md), make sure the namespace used below allows fault injection.

:::

## Step 1: Deploy a sample application

Deploy a simple HTTP echo service to act as the load-test target. Save the following manifest as `echo-server.yaml`:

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

Apply the manifest and wait for the Pods to be ready:

```sh
kubectl apply -f echo-server.yaml
kubectl -n jmeter-demo rollout status deployment/echo-server
```

The Deployment runs three replicas so that a Pod-level fault still leaves healthy replicas serving traffic, and Kubernetes replaces a killed Pod automatically.

Expose the Service locally and verify that it responds:

```sh
kubectl -n jmeter-demo port-forward svc/echo-server 8080:8080
```

In another terminal:

```sh
curl http://localhost:8080
```

Keep the `port-forward` running for the rest of the steps. JMeter sends load to `http://localhost:8080`.

## Step 2: Prepare the JMeter test plan

Download the ready-to-run test plan [jmeter-chaos-demo.jmx](/files/jmeter-chaos-demo.jmx). It contains a single thread group that issues `GET /` requests to the target for a fixed duration. You can tune it from the command line with `-J` properties:

| Property   | Default     | Meaning                    |
| ---------- | ----------- | -------------------------- |
| `host`     | `localhost` | Target host                |
| `port`     | `8080`      | Target port                |
| `threads`  | `10`        | Number of concurrent users |
| `duration` | `120`       | Test duration in seconds   |

If you prefer to build the plan yourself in the JMeter GUI, add a **Thread Group** and, under it, an **HTTP Request** sampler pointing at `localhost:8080` with path `/`. Set the thread group to run for a fixed duration so the load keeps flowing while you inject a fault.

## Step 3: Record a baseline

Run JMeter in non-GUI mode against the healthy service and generate an HTML report:

```sh
jmeter -n -t jmeter-chaos-demo.jmx \
  -Jhost=localhost -Jport=8080 -Jthreads=10 -Jduration=60 \
  -l baseline.jtl -e -o baseline-report
```

Open `baseline-report/index.html`. In the **Statistics** table, note the 99th percentile (`p99`) response time and the error percentage. These values are your [steady state](chaos-engineering-principles.md#define-steady-state): the behavior you expect the service to maintain while a fault is active.

## Step 4: Inject network latency under load

Start a longer load run in one terminal:

```sh
jmeter -n -t jmeter-chaos-demo.jmx \
  -Jhost=localhost -Jport=8080 -Jthreads=10 -Jduration=120 \
  -l delay.jtl -e -o delay-report
```

While the load is running (for example, about 30 seconds in), inject a network delay in another terminal. Save the following as `network-delay.yaml`:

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

Apply it:

```sh
kubectl apply -f network-delay.yaml
```

The `duration: '30s'` makes Chaos Mesh recover the fault automatically after 30 seconds. Choose a `latency` well above the baseline response time so the effect is clear.

When the run finishes, open `delay-report/index.html`. The **Response Times Over Time** and **Response Time Percentiles Over Time** charts show latency rising during the fault window and returning toward the baseline after recovery. Compare the `p99` and error percentage in the **Statistics** table with the baseline.

## Step 5: Inject a Pod failure under load

Repeat the load run, this time injecting a Pod kill. Start the load:

```sh
jmeter -n -t jmeter-chaos-demo.jmx \
  -Jhost=localhost -Jport=8080 -Jthreads=10 -Jduration=120 \
  -l podkill.jtl -e -o podkill-report
```

While the load is running, save the following as `pod-kill.yaml` and apply it:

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

`mode: one` kills a single replica. In `podkill-report/index.html`, look for a brief rise in errors or latency as the Pod is killed, followed by recovery as the Deployment schedules a replacement and the remaining replicas keep serving. This tests whether a single-Pod loss is absorbed without violating your steady state.

## Step 6: Clean up

Delete any experiments that are still active, then remove the sample application. Deleting a Chaos Mesh experiment restores the injected fault immediately; see [Clean up Chaos Experiments](clean-up-chaos-experiments.md).

```sh
kubectl delete -f network-delay.yaml --ignore-not-found
kubectl delete -f pod-kill.yaml --ignore-not-found
kubectl delete -f echo-server.yaml
```

Stop the `port-forward` process when you are done.

## Interpret the results

For each fault, compare three windows: before injection, while the fault is active, and after recovery. A meaningful conclusion needs evidence that the fault actually reached its targets. Check the experiment's conditions and events as described in [Inspect Chaos Experiments](inspect-chaos-experiments.md); when `AllInjected` is `True`, the fault was applied to every selected target.

Then ask whether the service held its steady state. If `p99` or the error rate crossed your acceptable threshold during the fault, you have found a resilience gap worth addressing. If the service recovered quickly once the fault ended, that is evidence the recovery mechanisms work under load. [Principles of Chaos Engineering](chaos-engineering-principles.md) describes how to frame these observations as a testable hypothesis.

## What's next

- Correlate JMeter results with the exact timing of Chaos Mesh events using the [Grafana data source plugin](use-grafana-data-source.md).
- Run load-plus-chaos checks automatically in CI with [Integrate Chaos Mesh to GitHub Actions](integrate-chaos-mesh-into-github-actions.md).
