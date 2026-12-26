# Week 11 Day 6 — Kubernetes Workload Deployment, Service Networking and Recovery

## 1. Project Overview

This lab forms part of my 12-week Cloud Engineering
Transition Program.

Building on the Kubernetes cluster provisioned on Day 5,
this lab demonstrates practical workload deployment,
declarative infrastructure management, controller
reconciliation, rolling updates, rollback, Service
networking and application recovery.

All experiments were conducted against a local Kubernetes
cluster between December 21 and December 26, 2026.

| Final Result | Evidence |
|---|---|
| Deployment availability | 2/2 replicas |
| Application Pods | 4/4 Running |
| Container restarts | 0 |
| ReplicaSets retained | 3 |
| Service endpoints | 2 |
| External HTTP verification | Two successful tests |
| Declarative drift | None detected |
| Manifest integrity | All checksums preserved |
| Namespace investigation | Resolved |

## 2. Learning Objectives

- Deploy and inspect standalone Kubernetes Pods.
- Manage workloads using declarative YAML manifests.
- Understand Deployment and ReplicaSet ownership.
- Understand horizontal workload scaling.
- Perform rolling updates and investigate failed rollouts.
- Restore a healthy Deployment revision.
- Demonstrate controller-driven Pod replacement.
- Configure internal application connectivity using Services.
- Understand Service selectors and EndpointSlices.
- Verify application connectivity from the host.
- Detect declarative configuration drift.
- Troubleshoot namespace-related resource visibility.
- Preserve existing infrastructure during controlled experiments.

## 3. Technology Stack

| Component | Configuration |
|---|---|
| Host | Apple Silicon M1 MacBook Air |
| Host operating system | macOS |
| Outer container runtime | Docker Desktop |
| Kubernetes distribution | K3s |
| Cluster provisioning | k3d |
| Kubernetes CLI | kubectl |
| Cluster | k3d-cloud-lab |
| Kubernetes API | https://127.0.0.1:6550 |
| Node | k3d-cloud-lab-server-0 |
| Namespace | week11-day6 |
| Application | NGINX |
| Final observed application version | 1.31.11 |
| Version control | Git and GitHub |

The cluster was provisioned during Day 5.
See [Day 5 documentation](../day5/README.md)
for the original environment configuration.

## 4. System Architecture

```mermaid
flowchart TD
    CLI[kubectl] --> API[Kubernetes API]

    subgraph LAB[Namespace: week11-day6]
        D[NGINX Deployment]
        RS[Active ReplicaSet]
        OLD[Previous ReplicaSets - zero replicas]
        P1[Deployment Pod 1]
        P2[Deployment Pod 2]
        S[ClusterIP Service - port 8080]
        E[EndpointSlice - port 80]
        IP[Imperative standalone Pod]
        DP[Declarative standalone Pod]

        D --> RS
        D --> OLD
        RS --> P1
        RS --> P2
        S -. selector .-> E
        E -. backend membership .-> P1
        E -. backend membership .-> P2
    end

    API --> D
    API --> S
    API --> IP
    API --> DP
```

The Deployment manages its Pods indirectly through a
ReplicaSet. The Service selects the Deployment Pods
using their application labels.

The standalone Pods are not owned by the Deployment
and are not selected by its Service.

The EndpointSlice describes backend membership; it is
not an application traffic proxy.

## 5. Namespace and Environment Safety

All application resources are isolated within the
week11-day6 namespace.

Before executing infrastructure commands, verify the
expected local Kubernetes environment.

```bash
kubectl config current-context

kubectl config view --minify \
  -o jsonpath='{.clusters[0].cluster.server}'

kubectl get namespace week11-day6
```

Expected context:

    k3d-cloud-lab

Expected API endpoint:

    https://127.0.0.1:6550

Use explicit namespace arguments when inspecting or
modifying lab resources.

```bash
kubectl -n week11-day6 get \
  deployment,replicaset,pod,service,endpointslice -o wide
```

Do not execute the reproduction commands against an
existing environment without reviewing its current state.

## 6. Imperative Pod Provisioning

The imperative workload was created directly through
the Kubernetes CLI.

Resource name:

    nginx-pod

An imperative command instructs Kubernetes to perform
an operation directly. It is useful for experimentation
and troubleshooting, but does not by itself provide a
version-controlled desired-state definition.

Final verification confirmed that nginx-pod remained
Running with zero container restarts.

```bash
kubectl -n week11-day6 get pod nginx-pod -o wide
```

A standalone Pod does not have a Deployment or
ReplicaSet controller responsible for recreating it
after deletion.

Container restart behavior is distinct from Pod
replacement.

## 7. Declarative Pod Provisioning

The declarative standalone Pod is defined in
[pod.yaml](pod.yaml).

| Property | Configuration |
|---|---|
| Resource name | nginx-declarative |
| Namespace | week11-day6 |
| Container | nginx |
| Container port | 80/TCP |
| CPU request | 50m |
| CPU limit | 100m |
| Memory request | 32Mi |
| Memory limit | 64Mi |
| Restart policy | Always |
| Image pull policy | IfNotPresent |

The manifest pins the container image by digest.

Security configuration includes:

- Disabled automatic ServiceAccount token mounting.
- RuntimeDefault seccomp profile.
- Disabled privileged execution.
- Disabled privilege escalation.

These settings reduce selected container security risks
but do not establish complete workload hardening.

Read-only verification:

```bash
kubectl get -f week11/day6/pod.yaml -o wide
kubectl diff -f week11/day6/pod.yaml
```

The final declarative drift inspection returned no
differences.

## 8. Deployment Configuration

The controller-managed workload is defined in
[deployment.yaml](deployment.yaml).

| Property | Configuration |
|---|---|
| Deployment | nginx-deployment |
| Desired replicas | 2 |
| Selector | app=nginx-deployment |
| Update strategy | RollingUpdate |
| Maximum surge | 1 |
| Maximum unavailable | 0 |
| Minimum ready seconds | 5 |
| Progress deadline | 120 seconds |
| Revision history limit | 3 |
| Termination grace period | 30 seconds |

The final Deployment image is pinned to:

    docker.io/library/nginx@sha256:a8fb18930226142341addf4d27fec1a9960d21391d1240e3ece1a2b694624ec8

Each replica requests 50m CPU and 32Mi memory, with
limits of 100m CPU and 64Mi memory.

The Deployment uses an HTTP readiness probe against
the application root path on the named http port.

| Readiness Probe | Value |
|---|---|
| Path | / |
| Port | http (80) |
| Initial delay | 2 seconds |
| Period | 5 seconds |
| Timeout | 2 seconds |
| Success threshold | 1 |
| Failure threshold | 3 |

Readiness determines whether a Pod is eligible to
receive normal Service traffic.

The manifest does not configure startup or liveness
probes.

```bash
kubectl -n week11-day6 get deployment nginx-deployment
kubectl -n week11-day6 describe deployment nginx-deployment
kubectl -n week11-day6 rollout status deployment/nginx-deployment
```

## 9. Horizontal Scaling and Reconciliation

Horizontal scaling changes the desired number of
application replicas.

The Deployment controller reconciles the desired
configuration through its ReplicaSets.

```mermaid
flowchart LR
    A[Desired replica count] --> B[Deployment controller]
    B --> C[ReplicaSet]
    C --> D[Actual Pods]
    D -. observed state .-> B
```

Scaling a Deployment differs from manually creating
additional standalone Pods because the controller
maintains the declared replica count.

The final Deployment converged to two desired,
two updated and two available replicas.

Exact historical scaling measurements are not included
because the complete experiment logs were not available
during this documentation review.

## 10. Rolling Updates

The Deployment uses a RollingUpdate strategy with
maxSurge=1 and maxUnavailable=0.

For a desired replica count of two, this permits an
additional Pod during a normal rolling update while
requiring the controller to maintain the configured
availability target.

These settings do not independently guarantee zero
application downtime.

Image digests provide immutable image references,
unlike mutable image tags.

```bash
kubectl -n week11-day6 rollout history \
  deployment/nginx-deployment

kubectl -n week11-day6 get replicasets -o wide
```

The final resource inventory confirmed that previous
ReplicaSets were retained.

## 11. Failed Rollout and Recovery

A controlled rollout experiment introduced an invalid
NGINX image reference.

The failed revision used:

    docker.io/library/nginx:nonexistent-w11-d6-roll-exp002-20261226

The Deployment was subsequently restored to a healthy
image revision.

The final ReplicaSet inventory was:

| ReplicaSet Suffix | Desired | Ready | State |
|---|---:|---:|---|
| 5b5f97f9c9 | 2 | 2 | Active healthy revision |
| 7cffb6974b | 0 | 0 | Previous revision |
| 7f5ffbc5c4 | 0 | 0 | Failed rollout revision |

The failed revision remained available as historical
evidence but had no active Pods.

This demonstrates the distinction between retaining
revision history and running application workloads.

Recovery verification confirmed the expected image,
replica count and resource health.

The exact historical rollout duration and complete
acceptance-criteria logs are not reproduced here.

## 12. Declarative Reconciliation

Declarative configuration describes the intended
resource state.

The Kubernetes API and controllers maintain and
reconcile applicable resource properties.

The kubectl diff command compares live resources with
the configuration that would result from applying
the supplied manifests.

```bash
kubectl diff -f week11/day6/pod.yaml
kubectl diff -f week11/day6/deployment.yaml
kubectl diff -f week11/day6/service.yaml
```

| Exit Code | Meaning |
|---|---|
| 0 | No differences |
| 1 | Differences detected |
| Greater than 1 | Execution error |

All three final drift checks passed.

No additional apply operation was required.

A successful diff is a point-in-time configuration
comparison, not proof of continuous GitOps
reconciliation or application availability.

## 13. ClusterIP Service Provisioning

The Service is defined in [service.yaml](service.yaml).

| Property | Configuration |
|---|---|
| Name | nginx-service |
| Type | ClusterIP |
| Observed ClusterIP | 10.43.200.121 |
| Selector | app=nginx-deployment |
| Service port | 8080/TCP |
| Target port | http (80/TCP) |
| Session affinity | None |
| Publish not-ready addresses | false |

The Service provides a stable internal network
destination while individual Pod addresses can change.

The observed ClusterIP is assigned by Kubernetes
and is not explicitly pinned in the manifest.

A fresh deployment may receive a different ClusterIP.

```bash
kubectl -n week11-day6 get service nginx-service -o wide

kubectl -n week11-day6 get endpointslices \
  -l kubernetes.io/service-name=nginx-service -o wide
```

## 14. Service Networking

The Service selects Pods carrying the
app=nginx-deployment label.

The final EndpointSlice was:

    nginx-service-f6bnc

| Backend | IP Address | Port |
|---|---|---|
| Surviving Deployment Pod | 10.42.0.17 | 80 |
| Replacement Deployment Pod | 10.42.0.19 | 80 |

```mermaid
flowchart TD
    C[In-cluster HTTP client]
    S[nginx-service - ClusterIP port 8080]
    P1[Pod 10.42.0.17 port 80]
    P2[Pod 10.42.0.19 port 80]

    C --> S
    S --> P1
    S --> P2
```

The Service configuration is independent of the
individual Pod IP addresses.

EndpointSlice membership reflects the current
backend addresses.

The diagram represents logical Service connectivity,
not proof of a particular load-balancing algorithm
or equal traffic distribution.

## 15. Pod Replacement and Service Recovery

A controlled Pod replacement experiment tested
Deployment reconciliation and Service endpoint recovery.

The authorized old Deployment Pod was removed while
the Deployment retained its desired replica count.

The responsible controller created a replacement Pod.

| Replacement Property | Observed Value |
|---|---|
| Name | nginx-deployment-5b5f97f9c9-bxr5j |
| UID | d7e88030-52fb-4740-b110-07d2ea41f473 |
| IP address | 10.42.0.19 |
| Owning ReplicaSet | nginx-deployment-5b5f97f9c9 |
| Final readiness | 1/1 |
| Final container restarts | 0 |

Final recovery verification confirmed:

- The authorized old Pod no longer existed.
- The three protected Pod runtime identities remained.
- The replacement used the expected image and owner.
- The Deployment returned to two available replicas.
- All three original ReplicaSets remained present.
- The original Service identity was preserved.
- The original EndpointSlice included the replacement.
- All four application Pods were healthy.

The Service ClusterIP remained 10.43.200.121.

This demonstrates controller-driven Pod replacement
and backend membership recovery.

It does not establish node-failure recovery,
production high availability or guaranteed zero downtime.

## 16. External Access Through Port-Forwarding

A temporary kubectl port-forward provided application
access from the MacBook without changing the Service
type or exposing a public endpoint.

Reproduction instructions:

```bash
kubectl -n week11-day6 port-forward \
  --address 127.0.0.1 \
  service/nginx-service 18087:8080
```

From a separate terminal:

```bash
curl -i --max-time 10 http://127.0.0.1:18087/
```

Terminate the port-forward with Ctrl-C after testing.

Verify that the local listener has been removed:

```bash
lsof -nP -iTCP:18087 -sTCP:LISTEN
```

The verification was performed twice on December 26,
2026.

| Observation | First Test | Second Test |
|---|---|---|
| HTTP response time UTC | 21:55:44 | 21:59:45 |
| HTTP status | 200 | 200 |
| NGINX version | 1.31.11 | 1.31.11 |
| Response size | 896 bytes | 896 bytes |
| Listener cleanup | Passed | Passed |
| Manifest integrity | Passed | Passed |

Both response bodies produced the same SHA-256:

    201cd1bf3d32e7f5fd8aa22c6de5370852fe03fb654ee22d345dd82f16a246a0

```mermaid
flowchart LR
    H[MacBook localhost port 18087]
    K[kubectl port-forward]
    A[Kubernetes API]
    P[Selected Deployment Pod port 80]

    H --> K
    K --> A
    A --> P
```

When targeting a Service, kubectl resolves a backing
Pod and forwards to its target port.

This does not exercise the normal ClusterIP
load-balancing data path.

The test verifies host-to-application connectivity
through the Kubernetes API, not public accessibility
or independent HTTP testing of every replica.

## 17. Namespace Troubleshooting

During final drift inspection, the resource health
command unexpectedly displayed only the default
Kubernetes Service and its EndpointSlice.

The declarative drift checks had nevertheless passed.

### Investigation

```bash
kubectl config view --minify \
  -o jsonpath='{..namespace}'

kubectl get namespaces

kubectl get deployment,replicaset,pod,service,endpointslice \
  --all-namespaces -o wide

kubectl get -f week11/day6/deployment.yaml -o wide
```

### Root Cause

The current context used the default namespace,
while the application manifests explicitly declared
week11-day6.

The earlier resource inventory command omitted the
namespace argument.

The resources were not missing or deleted.

### Resolution

```bash
kubectl -n week11-day6 get \
  deployment,replicaset,pod,service,endpointslice -o wide
```

No resource recreation, manifest modification or
context namespace change was necessary.

This incident demonstrates the importance of
validating inspection scope before attempting
infrastructure remediation.

## 18. Final Resource Health and Manifest Integrity

Final resource inventory was inspected on
December 26, 2026 at 22:03 UTC.

| Resource | Final State |
|---|---|
| nginx-deployment | 2/2 available |
| nginx-declarative | Running, 0 restarts |
| nginx-pod | Running, 0 restarts |
| nginx-deployment-5b5f97f9c9-4dzlg | Running, 0 restarts |
| nginx-deployment-5b5f97f9c9-bxr5j | Running, 0 restarts |
| ReplicaSets | 3 retained |
| nginx-service | ClusterIP, port 8080 |
| EndpointSlice | 2 expected backends |

Manifest SHA-256 values:

```text
237c9b85ec494b4d117bcad1decf3ddcf661136fd73a934ce979647ae80fccef  deployment.yaml
c525d56b47d1e952bfdb315a94f61478590d7c4663c5b0d15f05cb300c175779  pod.yaml
b8cd7a447cd6982c3150d5bbbfb87c8b8db09e590960b0dad87d642d2cce7e41  service.yaml
```

Verification commands from the repository root:

```bash
shasum -a 256 week11/day6/*.yaml

kubectl -n week11-day6 get \
  deployment,replicaset,pod,service,endpointslice -o wide

kubectl diff -f week11/day6/pod.yaml
kubectl diff -f week11/day6/deployment.yaml
kubectl diff -f week11/day6/service.yaml
```

All three manifests remained unchanged throughout
the final verification process.

## 19. Limitations and Production Considerations

This lab uses a local single-node Kubernetes cluster.

The following are not established by the final
verification evidence:

- Multi-node or multi-zone high availability.
- Recovery from physical node failure.
- Guaranteed uninterrupted application availability.
- Public internet accessibility.
- Equal traffic distribution between replicas.
- Production TLS termination.
- Complete container security hardening.
- Continuous GitOps reconciliation.
- Production monitoring and alerting.

The final manifests do not define an Ingress,
HorizontalPodAutoscaler, NetworkPolicy,
PodDisruptionBudget, ConfigMap or Secret.

Additional production considerations include:

- Multi-node infrastructure and failure-domain separation.
- Appropriate startup and liveness probes.
- Network segmentation and least-privilege access.
- Centralized logging and application monitoring.
- Image scanning and supply-chain verification.
- Automated deployment validation.
- Backup and disaster recovery planning.

These are future improvements rather than claims
about the completed lab.

## 20. Lessons Learned

- Desired state and actual state must be independently
  inspected.
- A successful API response does not establish
  application functionality.
- Deployments provide controller-managed reconciliation.
- Container restarts differ from Pod replacement.
- Image digests improve deployment reproducibility.
- Readiness influences Service backend eligibility.
- Services decouple stable network destinations from
  changing Pod addresses.
- Rollback history can be retained without running
  failed application revisions.
- Port-forwarding is useful for temporary diagnostics.
- Namespace scope must be verified before diagnosing
  apparently missing resources.
- Infrastructure changes should be supported by
  measurable acceptance criteria.
- Operational safety includes preserving unrelated
  workloads and avoiding unnecessary remediation.

## 21. Repository Artifacts

```text
week11/day6/
├── README.md
├── deployment.yaml
├── pod.yaml
└── service.yaml
```

The three YAML files define the final declarative
application configuration.

The namespace and local Kubernetes cluster must
already exist before reproducing the deployment.

The imperative standalone Pod is not represented by
a separate declarative manifest in this directory.

The final lab infrastructure was left running in
its verified healthy state.
