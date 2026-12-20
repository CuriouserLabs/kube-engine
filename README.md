# @curiouserlabs/kube-engine

A tick-based Kubernetes cluster simulator with a `kubectl` console, in plain TypeScript. It runs
in browsers and in Node, with no framework and no network. It powers
[Kubetopia](https://github.com/CuriouserLabs/Kubetopia), a game for learning Kubernetes.

## Install

```sh
npm install @curiouserlabs/kube-engine
```

It is an ES module and needs Node 22 or later, or any modern browser through a bundler.

## What it simulates

- **A control loop**: `tick()` advances the cluster by one step (about one second). Deployments
  are reconciled, Pending pods are scheduled by their CPU and memory requests, containers start,
  crash and restart, and pods on a NotReady node go `Unknown` and are eventually evicted.
- **A kubectl console**: `runKubectl(cluster, "kubectl get pods")` returns the text real kubectl
  would print, for a useful subset of commands (`KUBECTL_HELP` lists them).
- **YAML manifests**: `applyYaml` applies Deployments, Services, ConfigMaps and Secrets with the
  API server's validation, and the `*ToYaml` functions give the YAML views.

## Example

```ts
import { emptyCluster, makeDeployment, makeNode, runKubectl, tick } from "@curiouserlabs/kube-engine";

const cluster = emptyCluster();
cluster.nodes.push(makeNode("worker-1"));
cluster.deployments.push(makeDeployment("web", { replicas: 2 }));
cluster.registry["web:1.0"] = { exists: true };

for (let i = 0; i < 10; i++) tick(cluster);
console.log(runKubectl(cluster, "kubectl get pods").output);
// NAME        READY   STATUS    RESTARTS   AGE
// web-…       1/1     Running   0          9s
// web-…       1/1     Running   0          9s
```

Apply YAML the same way `kubectl apply -f` would:

```ts
import { applyYaml } from "@curiouserlabs/kube-engine";

console.log(applyYaml(cluster, `apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
`));
// service/web-svc created
```

Invalid manifests throw a `ManifestError` with the API server's message.

Failures are data: an image in `cluster.registry` can be missing (`ImagePullBackOff`) or have
`crashes: true` (`CrashLoopBackOff`), and `failNode(cluster, name)` takes a node down.

## Where the simulator differs from a real cluster (on purpose)

Each shortcut is visible in the console rather than hidden:

- **One rollout strategy: `Recreate`.** Changing a pod template stops every old pod, then starts
  new ones, so a bad release is a full outage. Real Deployments default to `RollingUpdate`.
- **One container per pod, one label (`app`), one namespace (`default`).** No ReplicaSets are
  shown; pods are owned directly by their Deployment.
- **Requests only.** Scheduling uses CPU and memory *requests*, like the real scheduler. There are
  no limits and no live usage, so `kubectl top` reports that metrics-server is not installed.
- **`containerPort` is documentation**, as in real Kubernetes. The port an app listens on belongs
  to its image (`ImageInfo.listenPort`); readiness probes and a Service's `targetPort` must match
  that.
- **Missing ConfigMap and Secret references behave like the real kubelet:** a plain reference
  blocks the container (`CreateContainerConfigError`, no logs, 0 restarts); `optional: true` lets
  it start.
- **`kubectl edit secret` shows `stringData`** (plain text) for readability; `kubectl get secret
  <name> -o yaml` shows the base64 `data`.

## Development

```sh
npm install
npm run typecheck
npm test
npm run build
```

Tests use Node's built-in test runner (through `tsx`) and live in `test/`. The engine must stay
browser-safe: no Node-only APIs such as `fs`, `Buffer` or `process` in `src/`. The build checks
this, because it compiles `src/` without Node's types.

[AGENTS.md](AGENTS.md) has the rules for changes, for people and AI agents alike.

## Releasing

Versions are published to npm by a GitHub workflow when a GitHub release is created, with
trusted publishing and provenance. [RELEASING.md](RELEASING.md) has the steps.

## Licence

[MIT](LICENSE). Copyright (c) 2026 CuriouserLabs. The licence does not cover the Kubetopia name
or logo.
