# Week 11 Day 5 — Kubernetes Fundamentals

## 1. Project Overview

This lab forms part of my 12-week Cloud Engineering
Transition Program.

The objective was to develop a strong understanding of
Kubernetes architecture, container orchestration, workload
management, declarative configuration, networking, and
reconciliation.

Building on the Amazon ECS and Fargate exercises completed
on Day 4, this lab introduces Kubernetes as an extensible
container orchestration platform.

The practical component involved provisioning a lightweight,
single-node Kubernetes cluster using k3d and K3s on an
Apple Silicon MacBook Air while preserving existing local
cloud infrastructure.

Application workload deployment and functional Kubernetes
networking tests are reserved for Day 6.

## 2. Learning Objectives

- Understand Kubernetes architecture and orchestration.
- Explain control-plane and worker-node responsibilities.
- Understand the Kubernetes API and persistent cluster state.
- Explain scheduling and controller reconciliation.
- Distinguish container restarts from Pod replacement.
- Understand Pods, ReplicaSets, and Deployments.
- Select appropriate Kubernetes workload controllers.
- Understand Services, namespaces, ConfigMaps, and Secrets.
- Explain declarative configuration and configuration drift.
- Understand resource requests, limits, and health probes.
- Compare Kubernetes with Amazon ECS and Fargate.
- Provision and verify a lightweight local Kubernetes cluster.

## 3. Technology Stack

| Technology | Version / Configuration | Purpose |
|---|---|---|
| macOS | 26.1 | Host operating system |
| Apple Silicon | M1, ARM64, 8 GiB RAM | Host compute |
| Docker Desktop | 4.90.0 | Linux container environment |
| Docker Engine | 29.7.2 | Outer container runtime |
| kubectl | v1.36.1 | Kubernetes CLI |
| k3d | v5.9.0 | Local cluster provisioning |
| K3s | v1.35.5+k3s1 | Lightweight Kubernetes distribution |
| containerd | 2.2.3-k3s1 | Kubernetes container runtime |
| CoreDNS | Cluster DNS | Service discovery |
| Metrics Server | Cluster metrics | Resource monitoring |
| Local Path Provisioner | Local storage | Dynamic volume provisioning |
| Floci | 2.1.0 | Existing local AWS emulation |
| Git and GitHub | main branch | Version control and documentation |

## 4. Kubernetes Architecture

Kubernetes is an open-source container orchestration
platform that manages containerized workloads through
declarative APIs and continuous reconciliation.

Its architecture separates cluster management responsibilities
from application execution.

### 4.1 Control Plane

The control plane exposes the Kubernetes API, manages
cluster state, schedules workloads, and coordinates
reconciliation.

### 4.2 Worker Nodes

Worker nodes provide compute, memory, networking, and
container execution capabilities for application workloads.

Control-plane and worker responsibilities can coexist on
the same node, as demonstrated by the single-server K3s
cluster provisioned in this lab.

### 4.3 Logical Architecture

```mermaid
flowchart TD
    U[kubectl / API Client] --> API[kube-apiserver]

    subgraph CP[Control Plane]
        API <--> ETCD[(etcd)]
        SCH[kube-scheduler] <--> API
        CM[kube-controller-manager] <--> API
    end

    subgraph W1[Worker Node 1]
        K1[kubelet]
        R1[Container Runtime]
        P1[Application Pods]
        K1 --> R1
        R1 --> P1
    end

    subgraph W2[Worker Node 2]
        K2[kubelet]
        R2[Container Runtime]
        P2[Application Pods]
        K2 --> R2
        R2 --> P2
    end

    API <--> K1
    API <--> K2
```

This diagram represents a conceptual Kubernetes cluster,
not the exact single-node K3s topology used in this lab.

### 4.4 High Availability

Production Kubernetes clusters can use multiple control-plane
nodes to reduce single points of failure.

High availability depends on datastore quorum, API load
balancing, infrastructure redundancy, and failure-domain
separation.

Multiple control-plane nodes alone do not guarantee
uninterrupted availability.

## 5. Control-Plane Components

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the API and processes authenticated, authorized, and admitted requests |
| etcd | Persistent, strongly consistent key-value storage for standard Kubernetes API state |
| kube-scheduler | Selects eligible nodes for unscheduled Pods |
| kube-controller-manager | Runs controllers that reconcile cluster resources |
| cloud-controller-manager | Optional integration with supported cloud infrastructure |

### 5.1 API Request Lifecycle

A typical Kubernetes resource creation request involves:

1. Authentication.
2. Authorization.
3. Admission processing and validation.
4. Persistence of the accepted resource.
5. Asynchronous reconciliation by relevant controllers.

A successful API response confirms that a request was
accepted. It does not prove that the application is
operational.

### 5.2 etcd and Quorum

etcd stores Kubernetes API objects and cluster state.
It does not normally store container images, application
logs, or application database contents.

Quorum is calculated as:

    quorum = floor(number_of_members / 2) + 1

| etcd Members | Required Quorum | Tolerated Member Failures |
|---:|---:|---:|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Loss of quorum prevents consensus writes and linearizable
reads. Normal cluster management is therefore disrupted.

Existing workloads may continue running, but uninterrupted
application availability is not guaranteed.

The local single-server K3s configuration normally uses
SQLite by default. Its actual datastore configuration was
not independently inspected during this lab.

### 5.3 Scheduling

The scheduler filters and scores eligible nodes based on
resource requests, placement constraints, taints, tolerations,
affinity, and other scheduling requirements.

The scheduler assigns Pods to nodes but does not directly
start containers.

## 6. Worker-Node Components

| Component | Responsibility |
|---|---|
| kubelet | Reconciles assigned Pods and reports node and Pod status |
| Container runtime | Pulls images and manages container execution |
| kube-proxy | Implements Service traffic forwarding where used |
| CNI plugin | Configures Pod networking |
| CSI driver | Integrates supported storage systems |

### 6.1 Standardized Interfaces

- CRI: Container Runtime Interface.
- CNI: Container Network Interface.
- CSI: Container Storage Interface.
- OCI: Open Container Initiative specifications.

Kubernetes can execute compatible Docker-built images
through containerd without requiring Docker Engine as its
internal container runtime.

Image compatibility still depends on the operating system,
CPU architecture, and supported image format.

### 6.2 Container Restart vs. Pod Replacement

A failed container can be restarted by the kubelet according
to the applicable restart policy while retaining its Pod
identity.

When a controller-managed Pod is deleted, the responsible
controller can create a replacement Pod with a new identity.

Replacement is asynchronous and depends on available
infrastructure and scheduling capacity.

### 6.3 Health Probes

| Probe | Purpose | Failure Response |
|---|---|---|
| Startup | Determines whether initialization has completed | Container termination after the configured failure threshold |
| Liveness | Detects an unhealthy or unresponsive container | Container termination after the configured failure threshold |
| Readiness | Determines eligibility to receive normal Service traffic | Marks the container unready without directly restarting it |

Startup and liveness probe termination is followed by
restart behavior according to the applicable restart policy.

Readiness failures normally mark corresponding Service
endpoints as not ready.

Liveness probes should generally avoid unnecessary
dependencies on external services to prevent cascading
container restarts.

### 6.4 Resource Requests and Limits

Resource requests inform scheduling and resource allocation.

Resource limits constrain runtime resource consumption.
CPU limits normally result in throttling, while exceeding
memory limits can result in OOM termination.

Example scheduling scenario:

| Property | CPU |
|---|---:|
| Node allocatable capacity | 4000m |
| Existing CPU requests | 3500m |
| Remaining request capacity | 500m |
| Actual CPU utilization | 1000m |
| Incoming Pod CPU request | 600m |

The incoming Pod cannot be scheduled on this node under
the stated conditions because its request exceeds the
remaining request capacity.

Low instantaneous CPU utilization does not override
resource-request accounting.

### 6.5 Common Troubleshooting Symptoms

| Symptom | Possible Cause | Investigation |
|---|---|---|
| Pending | Scheduling, storage, or initialization constraints | Describe Pod and inspect events |
| CrashLoopBackOff | Repeated container failures | Inspect current and previous logs |
| ImagePullBackOff | Image retrieval failure | Inspect image configuration and events |
| OOMKilled | Memory exhaustion or limit violation | Inspect container termination state |
| Running but not Ready | Readiness failure | Inspect probes and application logs |
| NotReady node | Node health or communication failure | Describe node and inspect conditions |

## 7. Kubernetes Resource Objects

### 7.1 Resource Structure

Kubernetes manifests commonly include:

- apiVersion: API group and version.
- kind: Resource type.
- metadata: Resource identity and descriptive information.
- spec: Desired configuration, where applicable.
- status: Reported resource state, where applicable.

Not every Kubernetes resource has both spec and status.

### 7.2 Pods, ReplicaSets, and Deployments

A Pod is the smallest deployable Kubernetes workload unit.

Containers within a Pod share a network namespace and can
communicate through localhost. They can also share configured
volumes.

A ReplicaSet maintains a desired number of matching Pods.

A Deployment manages ReplicaSets and supports declarative
scaling, rolling updates, and rollbacks.

```mermaid
flowchart TD
    D[Deployment: 3 replicas] --> RS[ReplicaSet]
    RS --> P1[Pod 1]
    RS --> P2[Pod 2]
    RS --> P3[Pod 3]
```

Deleting a standalone Pod does not normally cause automatic
replacement.

Deleting a Deployment-managed Pod can trigger ReplicaSet
reconciliation and replacement.

### 7.3 Workload Controller Selection

| Resource | Typical Use Case |
|---|---|
| Deployment | Stateless replicated applications |
| ReplicaSet | Maintaining a desired Pod count |
| StatefulSet | Workloads requiring stable identity and storage |
| DaemonSet | One Pod per eligible node |
| Job | Workloads that run to completion |
| CronJob | Scheduled creation of Jobs |

StatefulSets do not automatically implement database
replication, backups, or application-level failover.

### 7.4 Rolling Updates

Deployments support controlled application updates using
rolling update parameters such as maxSurge and
maxUnavailable.

For a Deployment with four replicas:

    maxSurge: 1
    maxUnavailable: 0

The strategy normally permits up to five non-terminating
Pods and attempts to maintain at least four available
replicas during the rollout.

During a normal rollout with healthy existing replicas,
the controller waits for sufficient new replicas to become
Available before scaling down healthy old replicas.
Unavailable old replicas may be scaled down separately.

A failing new version may stall rollout progress.
Kubernetes does not automatically roll back a Deployment
simply because its progress deadline is exceeded.

Rolling updates are designed to minimize downtime but
cannot guarantee zero downtime.

### 7.5 ConfigMaps and Secrets

ConfigMaps store non-sensitive application configuration.

Secrets store sensitive values such as credentials and
API tokens.

Both resources can be consumed through environment
variables or mounted volumes.

Environment variables are not automatically refreshed in
running containers.

Mounted configuration files can receive eventual updates,
except in cases such as subPath mounts. Applications may
need to reload their configuration.

Base64 encoding is not encryption. Secret encryption at
rest depends on cluster configuration.

Real credentials must not be committed to Git.

## 8. Declarative Configuration and Reconciliation

### 8.1 Imperative vs. Declarative Management

Imperative management specifies operations to perform.

Declarative management describes the desired configuration
that Kubernetes should attempt to maintain.

Both approaches ultimately interact with Kubernetes API
resources.

### 8.2 Reconciliation

Controllers observe relevant cluster resources, compare
desired configuration with observed conditions, and take
actions intended to reduce differences.

```mermaid
flowchart TD
    A[Desired State] --> B[Controller]
    C[Observed State] --> B
    B --> D{Difference Detected?}
    D -->|Yes| E[Reconciliation Action]
    E --> C
    D -->|No| F[Continue Monitoring]
    F --> B
```

Reconciliation is continuous and asynchronous.

Convergence is conditional on healthy components,
available capacity, valid configuration, and successful
application execution.

### 8.3 Configuration Drift and GitOps

Consider a Deployment configured in Git with three replicas.

If an administrator manually scales the live Deployment
to five replicas, native Kubernetes controllers attempt
to maintain five replicas.

Kubernetes does not automatically read the external Git
repository.

Reapplying the original manifest can restore the desired
count to three, subject to field ownership and other
controllers.

GitOps tools such as Argo CD and Flux can reconcile Git
configuration with live Kubernetes resources when
configured to manage those resources and correct drift.

```mermaid
flowchart TD
    G[Git Repository] --> GO[GitOps Controller]
    GO --> API[Live Kubernetes API Configuration]
    API --> KC[Native Kubernetes Controllers]
    KC --> W[Actual Workloads]
```

GitOps reconciliation and native Kubernetes reconciliation
operate at different levels.

## 9. Kubernetes Networking and Security

### 9.1 Pod Networking

Pods normally receive their own IP addresses through the
cluster networking implementation.

Pod IP addresses should not be treated as permanent
application endpoints.

Services provide stable discovery and connectivity
mechanisms for changing backend workloads.

### 9.2 Service Types

| Service Type | Purpose |
|---|---|
| ClusterIP | Stable internal Service endpoint |
| NodePort | Exposes a Service through configured node ports |
| LoadBalancer | Integrates with a supported load balancer implementation |
| ExternalName | DNS-based mapping to an external hostname |

LoadBalancer Services can be public or private depending
on the implementation and configuration.

Deleting a Service does not normally delete its backend
Pods.

### 9.3 Service Connectivity

Services can select backend Pods using labels.

EndpointSlices represent backend endpoint addresses,
ports, and readiness conditions.

Common connectivity failures include:

- Incorrect label selectors.
- Incorrect target ports.
- Unready backend Pods.
- Application listener failures.
- Network policy restrictions.
- DNS resolution failures.

The containerPort field documents the intended container
port but does not cause an application to listen on it.

### 9.4 Namespaces and Security Controls

Namespaces provide logical resource separation within a
shared Kubernetes cluster.

They are not equivalent to independent security boundaries.

| Control | Responsibility |
|---|---|
| RBAC | Controls access to Kubernetes API resources |
| NetworkPolicy | Defines supported network traffic restrictions |
| ResourceQuota | Limits aggregate namespace resource consumption |
| LimitRange | Defines resource defaults and constraints |
| Pod Security Admission | Enforces configured Pod security standards |

NetworkPolicy enforcement requires a compatible networking
implementation.

RBAC permissions are additive, and namespace resource
quotas do not guarantee physical capacity availability.

Production isolation requirements should consider shared
control-plane, node, kernel, and network failure domains.

## 10. Local Environment Assessment

### 10.1 Host Environment

The local Kubernetes environment was provisioned on an
Apple Silicon MacBook Air with the following characteristics.

| Property | Observed Configuration |
|---|---|
| Hardware model | MacBookAir10,1 |
| Processor | Apple M1 |
| Native architecture | ARM64 |
| Logical CPUs | 8 |
| Physical memory | 8 GiB |
| Operating system | macOS 26.1 |
| Shell | zsh |
| Docker context | desktop-linux |
| Docker VM memory | Approximately 3.825 GiB |

The machine was already hosting local AWS infrastructure
through Floci and Docker Desktop.

Preserving existing infrastructure was a primary
requirement throughout Kubernetes provisioning.

### 10.2 Native ARM64 Environment

The initial shell was operating under Rosetta translation.

The environment was inspected using architecture and
process-translation checks before switching to a native
ARM64 shell.

The native shell was opened using:

```bash
/usr/bin/arch -arm64 /bin/zsh -l
```

Native ARM64 execution was subsequently verified.

The Homebrew installation was located under
/opt/homebrew, consistent with the Apple Silicon
Homebrew installation layout.

No permanent shell configuration changes were required.

### 10.3 Local Kubernetes Platform Selection

The following local Kubernetes options were considered.

| Platform | Characteristics |
|---|---|
| k3d | Runs lightweight K3s clusters inside Docker containers |
| kind | Runs Kubernetes nodes inside containers using upstream-oriented Kubernetes tooling |
| Minikube | Supports multiple local virtualization and container drivers |
| Docker Desktop Kubernetes | Integrated Kubernetes environment with Docker Desktop |

k3d was selected because it supports lightweight,
container-based Kubernetes clusters and allows explicit
control over cluster topology.

The decision was influenced by existing Docker workloads,
limited host storage, and the need to avoid unnecessary
infrastructure overhead.

No controlled resource benchmark comparing these platforms
was performed.

### 10.4 Resource Constraints

Before Kubernetes provisioning, the Docker VM had
approximately 2.98 GiB of available memory.

The host Data volume had approximately 15 GiB of available
storage and reported 93% utilization.

Storage was identified as the primary provisioning
constraint.

A conservative single-node architecture was selected
instead of a multi-node or highly available cluster.

Existing containers, volumes, images, and Floci persistent
data were not intentionally removed to free resources.

## 11. k3d Installation and Cluster Provisioning

### 11.1 Installation

The initial Homebrew installation attempt encountered an
architecture-related Rosetta error.

Installation succeeded using native ARM64 execution:

```bash
arch -arm64 brew install k3d
```

The installed k3d version was v5.9.0.

Homebrew also performed automatic cleanup of older formula
versions and cached files during installation.

This cleanup was an unintended package-manager side effect.
Its complete impact on unrelated host software was not
independently assessed.

No Docker resource deletion was observed in the installation
output.

Future Homebrew installations can disable automatic
installation cleanup when preservation is important:

```bash
HOMEBREW_NO_INSTALL_CLEANUP=1 arch -arm64 brew install k3d
```

This is a reference command and was not executed again
during this lab.

### 11.2 Tool Verification

The following versions were verified before or after
cluster creation.

| Component | Verified Version |
|---|---|
| k3d | v5.9.0 |
| kubectl client | v1.36.1 |
| Kubernetes server | v1.35.5+k3s1 |
| Kustomize | v5.8.1 |
| containerd | 2.2.3-k3s1 |

The kubectl client and Kubernetes server versions were
within the supported one-minor-version compatibility range.

### 11.3 Cluster Configuration

| Property | Configuration |
|---|---|
| Cluster name | cloud-lab |
| Kubernetes context | k3d-cloud-lab |
| Server nodes | 1 |
| Dedicated agent nodes | 0 |
| K3s image | rancher/k3s:v1.35.5-k3s1 |
| API endpoint | https://127.0.0.1:6550 |
| API load balancer | Enabled |
| Traefik | Disabled |
| High availability | Not configured |

The server node performs both control-plane and worker
responsibilities.

Traefik was disabled because an Ingress controller was
not required for the planned introductory workload labs.

### 11.4 Cluster Creation Command

The following command was executed successfully during
the provisioning stage.

```bash
DOCKER_CONTEXT=desktop-linux k3d cluster create cloud-lab \
  --servers 1 \
  --agents 0 \
  --image rancher/k3s:v1.35.5-k3s1 \
  --api-port 127.0.0.1:6550 \
  --k3s-arg '--disable=traefik@server:0' \
  --kubeconfig-update-default=true \
  --kubeconfig-switch-context=true \
  --wait \
  --timeout 300s
```

The cluster creation command completed successfully
after approximately 296 seconds.

The provisioning process created the cluster network,
image volume, server container, API load balancer,
and auxiliary tools container.

The command also updated the local kubeconfig and
selected the new Kubernetes context.

This command is retained for reproducibility. It should
not be rerun against the existing cluster without first
reviewing the current environment.

## 12. Cluster Architecture and Verification

### 12.1 Actual Local Architecture

```mermaid
flowchart TD
    HOST[Apple Silicon MacBook Air]
    CLI[kubectl v1.36.1]

    HOST --> CLI

    subgraph VM[Docker Desktop Linux VM]
        subgraph K3D[k3d cloud-lab]
            LB[k3d API Load Balancer]
            TOOLS[k3d Tools Container]

            subgraph SERVER[K3s Server Node]
                CP[Control Plane]
                KL[kubelet]
                CR[containerd]
                DNS[CoreDNS]
                LP[Local Path Provisioner]
                MS[Metrics Server]

                CP <--> KL
                KL --> CR
                CR --> DNS
                CR --> LP
                CR --> MS
            end

            LB --> CP
        end

        FLOCI[Floci]
        EC2[Two EC2 Containers]
        RDS[Three RDS Containers]
        ECS[Two ECS Containers]

        FLOCI -.-> EC2
        FLOCI -.-> RDS
        FLOCI -.-> ECS
    end

    CLI -->|Local API port 6550| LB
```

This diagram represents logical component relationships
rather than exact network packet paths.

The Floci-managed infrastructure is separate from the
Kubernetes cluster but shares the Docker Desktop VM.

### 12.2 Container Runtime Layers

Docker Engine runs the outer k3d node containers.

Within the K3s server container, containerd manages
Kubernetes workload containers.

Kubernetes workload resource consumption is therefore
nested within the outer Docker environment.

The k3d API load balancer provides access to the Kubernetes
API. It is not a Kubernetes application LoadBalancer
Service and does not represent an additional worker node.

### 12.3 Verification Commands

The following commands were used to inspect cluster
configuration, API connectivity, nodes, and system
workloads.

```bash
k3d cluster list

kubectl config get-contexts

kubectl config current-context

kubectl --context=k3d-cloud-lab \
  --request-timeout=15s cluster-info

kubectl --context=k3d-cloud-lab version

kubectl --context=k3d-cloud-lab get nodes -o wide

kubectl --context=k3d-cloud-lab get pods -A -o wide

kubectl --context=k3d-cloud-lab get services -A

kubectl --context=k3d-cloud-lab top nodes

kubectl --context=k3d-cloud-lab top pods -A
```

These commands are documented as references to the
completed verification process.

### 12.4 Node Verification

| Property | Observed Result |
|---|---|
| Node name | k3d-cloud-lab-server-0 |
| Node status | Ready |
| Node role | control-plane |
| Kubernetes version | v1.35.5+k3s1 |
| Internal IP | 172.24.0.3 |
| External IP | None |
| Operating system image | K3s v1.35.5+k3s1 |
| Kernel version | 7.0.12-linuxkit |
| Container runtime | containerd://2.2.3-k3s1 |

One server node was available and no dedicated agent
nodes were configured.

The Ready condition confirmed that the node was reporting
readiness at the time of inspection.

It did not independently establish application availability.

### 12.5 System Pod Verification

All three observed system Pods were Running and Ready.

| Component | Namespace | Pod IP | Ready | Restarts |
|---|---|---|---|---:|
| CoreDNS | kube-system | 10.42.0.2 | 1/1 | 0 |
| Local Path Provisioner | kube-system | 10.42.0.3 | 1/1 | 0 |
| Metrics Server | kube-system | 10.42.0.4 | 1/1 | 0 |

All three Pods were scheduled on the single K3s server node.

Traefik was absent, consistent with the cluster
configuration.

### 12.6 Service Verification

| Service | Namespace | ClusterIP | Ports |
|---|---|---|---|
| kubernetes | default | 10.43.0.1 | 443/TCP |
| kube-dns | kube-system | 10.43.0.10 | 53/UDP, 53/TCP, 9153/TCP |
| metrics-server | kube-system | 10.43.147.191 | 443/TCP |

All three observed Services used the ClusterIP type.

No external Service IP addresses were reported.

Service object existence was verified, but application
traffic forwarding and DNS resolution were not
independently tested.

### 12.7 Networking Layers

| Networking Layer | Observed Address Example |
|---|---|
| Host API access | 127.0.0.1:6550 |
| Docker node networking | 172.24.0.3 |
| Kubernetes Pod networking | 10.42.0.2 |
| Kubernetes Service networking | 10.43.0.1 |

These addresses represent different logical networking
layers and should not be treated as interchangeable.

### 12.8 Cluster Readiness Summary

The following conditions were verified during provisioning:

- Kubernetes API connectivity.
- Correct kubeconfig context.
- Compatible client and server versions.
- One Ready Kubernetes node.
- Three Running and Ready system Pods.
- Three ClusterIP Services.
- Working resource metrics retrieval.
- Preservation of eight existing running Docker containers.

The cluster was considered ready for introductory,
lightweight workload exercises.

Application deployment, DNS resolution, Service traffic,
persistent volume provisioning, and workload reconciliation
experiments remain scheduled for subsequent practical labs.

The cluster is a single-node learning environment and
does not provide production high availability.

## 13. Resource Utilization Analysis

### 13.1 Measurement Methodology

Resource measurements were collected before and after
Kubernetes cluster provisioning.

The observations included Docker container statistics,
Docker VM memory availability, host storage availability,
and Kubernetes resource metrics.

The following commands are retained as measurement
references:

```bash
docker --context desktop-linux stats --no-stream

docker --context desktop-linux exec floci \
  cat /proc/meminfo | grep -E '^(MemTotal|MemAvailable):'

df -h /System/Volumes/Data

kubectl --context=k3d-cloud-lab top nodes

kubectl --context=k3d-cloud-lab top pods -A
```

These measurements represent point-in-time observations
rather than controlled performance benchmarks.

### 13.2 Before and After Provisioning

| Metric | Before Kubernetes | After Kubernetes |
|---|---:|---:|
| Running Docker containers | 8 | 11 |
| Aggregate container memory | 555.999 MiB | 1105.555 MiB |
| Docker VM total memory | 3.825 GiB | 3.825 GiB |
| Docker VM available memory | 2.983 GiB | 2.420 GiB |
| Docker VM available memory percentage | 78.0% | 63.3% |
| Host available storage | 15 GiB | 13 GiB |
| Host Data volume utilization | 93% | 94% |

The aggregate observed container memory increased by
approximately 549.556 MiB.

Docker VM available memory decreased by approximately
576.2 MiB.

Host available storage decreased by approximately 2 GiB
based on rounded filesystem measurements.

These changes cannot be attributed exclusively to
Kubernetes because existing workloads and host processes
were also active during the measurement period.

### 13.3 Kubernetes Infrastructure Memory

| Docker Container | CPU | Memory |
|---|---:|---:|
| k3d-cloud-lab-server-0 | 9.73% | 531.8 MiB |
| k3d-cloud-lab-serverlb | 0.00% | 18.9 MiB |
| k3d-cloud-lab-tools | 0.01% | 7.195 MiB |
| Total | 9.74% | 557.895 MiB |

The K3s server accounted for approximately 95.3% of the
observed Kubernetes-related container memory.

The API load balancer and tools container accounted for
approximately 3.4% and 1.3%, respectively.

Docker CPU percentages should not be interpreted directly
as percentages of total host CPU capacity.

### 13.4 Kubernetes Node Metrics

| Metric | Observed Result |
|---|---:|
| Node CPU usage | 165m |
| Reported node CPU utilization | 2% |
| Node memory usage | 529 MiB |
| Reported node memory utilization | 13% |

A CPU measurement of 165m represents approximately
0.165 CPU cores, or 16.5% of one CPU core.

The reported node utilization percentage uses the
applicable node resource capacity as its denominator.

### 13.5 Kubernetes System Pod Metrics

| System Pod | CPU | Memory |
|---|---:|---:|
| CoreDNS | 11m | 18 MiB |
| Local Path Provisioner | 1m | 13 MiB |
| Metrics Server | 15m | 24 MiB |
| Total | 27m | 55 MiB |

Successful retrieval of node and Pod metrics confirmed
that the resource metrics pipeline was responding at
the time of inspection.

The metrics do not establish application performance
under load.

### 13.6 Avoiding Resource Double Counting

Kubernetes workloads execute inside the K3s server
container through the inner container runtime.

Their resource consumption is therefore nested within
the outer Docker environment.

Adding Kubernetes Pod memory measurements directly to
the K3s server Docker memory measurement would risk
double-counting workload resource consumption.

Docker container statistics, Kubernetes resource metrics,
and operating-system memory availability also use
different accounting methods and measurement intervals.

Their values should not be expected to match exactly.

### 13.7 Capacity Management Decision

The local environment retained approximately 2.42 GiB
of available Docker VM memory after provisioning.

However, host storage availability was approximately
13 GiB, with reported Data volume utilization of 94%.

Storage remained the primary resource constraint.

The following conservative lab-specific thresholds were
used to guide additional provisioning decisions.

| Available Host Storage | Provisioning Guidance |
|---|---|
| 20 GiB or more | Preferred operating margin |
| 10 to less than 20 GiB | Conditional lightweight provisioning |
| 5 to less than 10 GiB | Defer provisioning and investigate |
| Less than 5 GiB | Stop additional provisioning |

These thresholds are local engineering guidelines,
not official Kubernetes or Docker minimum requirements.

Additional Kubernetes nodes, large workloads, unnecessary
images, and resource-intensive experiments were deferred.

No destructive cleanup was authorized as part of this
capacity management decision.

## 14. Existing Infrastructure Preservation

### 14.1 Preservation Objective

The Kubernetes cluster was provisioned alongside existing
local AWS infrastructure managed through Floci.

The preservation objective was to retain the existing
running containers and avoid unnecessary modifications
to historical cloud resources.

### 14.2 Existing Running Container Inventory

The following container identities were observed before
and after Kubernetes provisioning.

| Infrastructure | Container ID | Post-Provisioning Memory |
|---|---|---:|
| Floci | b32f9a177836 | 294.4 MiB |
| EC2 instance | 1fd9009a8c3c | 66.16 MiB |
| EC2 instance | e6f4d6bee283 | 64.8 MiB |
| RDS database | b3a3d68fad46 | 21.76 MiB |
| RDS database | 72ac4fadaf50 | 21.36 MiB |
| RDS database | ac7c2444735b | 55.07 MiB |
| ECS service task | 892517f9d525 | 7.34 MiB |
| ECS service task | bceec8635c77 | 16.77 MiB |
| Total | 8 containers | 547.66 MiB |

All eight container identities remained present and
running after Kubernetes provisioning.

Floci also reported a healthy container status.

### 14.3 Newly Provisioned Containers

| Container | Container ID |
|---|---|
| k3d-cloud-lab-server-0 | c2107cac8878 |
| k3d-cloud-lab-serverlb | 23979472f2bc |
| k3d-cloud-lab-tools | c94a396164a7 |

The running container inventory increased from eight
to eleven.

The three additional containers corresponded to the
new Kubernetes environment.

### 14.4 Infrastructure Separation

```mermaid
flowchart TD
    VM[Docker Desktop Linux VM]

    VM --> AWS[Existing Floci Infrastructure]
    VM --> K8S[New k3d Kubernetes Infrastructure]

    AWS --> F[Floci]
    AWS --> EC[Two EC2 Containers]
    AWS --> DB[Three RDS Containers]
    AWS --> ES[Two ECS Containers]

    K8S --> KS[K3s Server]
    K8S --> LB[API Load Balancer]
    K8S --> KT[Tools Container]
```

The two environments share host and Docker VM resources
but represent separate orchestration environments.

The Kubernetes cluster does not manage the existing
Floci EC2, RDS, or ECS containers.

### 14.5 Persistent Data Protection

The verified Floci persistent data directory is:

    ~/cloud-engineering-journey/.floci-data

It is mounted into the Floci container at:

    /app/data

Floci uses hybrid storage mode.

The repository ignore configuration excludes the
persistent data directory from normal Git tracking.

The directory was also verified to contain no tracked
Git files at the beginning of the documentation stage.

No persistent data was intentionally deleted or modified
during Kubernetes provisioning.

### 14.6 Preservation Results

| Verification Objective | Result |
|---|---|
| Existing running container identities retained | 8/8 |
| Existing running containers remain running | 8/8 |
| Floci container health | Healthy |
| New Kubernetes containers identified | 3/3 |
| Intentional Docker resource deletion | None |
| Full historical application regression testing | Not performed |

The preservation result applies to the eight running
containers present immediately before Kubernetes
provisioning.

It does not establish complete historical resource
integrity or continuous application availability.

## 15. Environment Recovery Incident

### 15.1 Incident Overview

| Property | Recorded Value |
|---|---|
| Incident identifier | W11-D5-ENV-001 |
| Incident date | December 19, 2026 |
| Recorded interruption | Approximately 19:17:45 UTC |
| Affected running containers | 9 |
| Recovery classification | Operational recovery with exceptions |
| Root cause | Unconfirmed |

An unexpected local environment interruption occurred
before Kubernetes provisioning.

Nine previously running Docker containers were observed
in an exited state.

The recorded termination timestamps were concentrated
within approximately 8.848 milliseconds.

All nine containers reported exit code 255 and did not
report an OOMKilled condition.

These observations suggested a shared environment
interruption but did not establish its exact cause.

A host power interruption was reported, but the available
diagnostic evidence did not independently establish
the complete causal sequence.

### 15.2 Recovery Approach

The recovery process prioritized preservation of
existing containers, persistent volumes, and historical
cloud resources.

The existing Floci container was restarted after
authorization:

```bash
docker --context desktop-linux start floci
```

This command was executed during incident recovery and
is retained as a historical reference.

It is not an instruction to restart the currently
running environment.

Floci resumed operation using its existing persistent
data mount.

Managed infrastructure was subsequently observed to
recover through emulator-managed behavior.

### 15.3 Recovery Results

| Infrastructure | Previous Running Count | Recovered Running Count |
|---|---:|---:|
| Floci | 1 | 1 |
| EC2 Auto Scaling instances | 2 | 2 |
| RDS databases | 3 | 3 |
| ECS service tasks | 2 | 2 |
| Standalone ECS task | 1 | 0 |
| Total | 9 | 8 |

Eight of nine previously running workload slots were
restored, representing approximately 88.9% of the
pre-interruption running inventory.

All seven managed application infrastructure slots
were observed running.

The original Floci container was retained, while
managed EC2, RDS, and ECS workload containers were
recreated.

This is an operational inventory recovery measurement,
not a percentage of recovered application data.

### 15.4 EC2 Recovery Verification

The existing Auto Scaling Group, week5-web-asg, reported
two InService and Healthy replacement instances.

The desired capacity remained two.

Both replacement containers returned HTTP 200 responses
from their internal application listeners.

Both published SSH ports accepted TCP connections and
returned SSH protocol banners.

Authenticated SSH sessions, external application HTTP
connectivity, and load balancer routing were not
independently verified during this recovery.

Historical EC2 metadata inconsistencies remained
unresolved.

### 15.5 RDS Recovery Verification

Three replacement PostgreSQL containers were observed
running with persistent Docker volume mounts.

All three accepted PostgreSQL connections.

Read-only SQL queries verified database catalogs and
selected application records.

| Database Instance | Observed Application Data |
|---|---|
| week7-postgres | Two application tables containing six rows |
| week7-postgres-v2 | No application tables in the inspected database |
| week7-private-postgres | One application table containing three rows |

Eight expected historical application records were
confirmed present.

Nine application records were observed in total.

One additional temporary record differed from the
historically documented deletion outcome.

The discrepancy was preserved for future investigation
rather than modified.

The original historical baseline for week7-postgres-v2
was unavailable, so its empty application database could
not be conclusively classified.

Persistent volume creation timestamps predated the
incident, but exact pre-incident volume associations
were not independently established.

No application data loss was confirmed by the selected
checks. Complete database integrity was not established.

### 15.6 ECS Recovery Verification

The existing ECS service recovered to its desired
capacity of two running tasks.

Both replacement task containers returned successful
internal HTTP responses.

The standalone ECS task did not recover automatically.

The original standalone container was preserved in its
stopped state.

No manual standalone task recreation or decommissioning
was performed.

ECS aggregate task-count inconsistencies and historical
task metadata limitations remained unresolved.

### 15.7 Recovery Limitations

The incident investigation established operational
recovery of managed workloads but did not establish
the exact root cause.

Outstanding issues included:

- Unconfirmed interruption root cause.
- Standalone ECS task remaining stopped.
- Historical EC2 and ECS metadata inconsistencies.
- Incomplete original RDS volume association evidence.
- An additional historical database record discrepancy.
- Unverified historical baseline for week7-postgres-v2.
- Incomplete end-to-end application regression testing.

The dedicated Week 11 Day 3 PostgreSQL container was
already stopped before this incident and was excluded
from the nine-container recovery baseline.

Its persistent data and backup archive were not
revalidated during this recovery.

### 15.8 Engineering Decision

Further extensive incident investigation was deferred
to avoid unnecessary deviation from the Kubernetes
learning objectives.

The recovered environment was considered suitable
for the planned lightweight Kubernetes exercises,
subject to the documented exceptions and resource
constraints.

No destructive remediation, manual persistent-data
editing, or unnecessary infrastructure recreation
was performed.

This decision does not represent formal incident
resolution or acceptance of all outstanding risks.

## 16. Amazon ECS versus Kubernetes

### 16.1 Container Orchestration Comparison

Amazon ECS and Kubernetes both provide mechanisms for
deploying, scaling, and maintaining containerized
applications.

Amazon ECS is an AWS-native container orchestration
service.

Kubernetes is an extensible, open-source orchestration
platform available through self-managed installations
and managed cloud services.

### 16.2 Conceptual Resource Mapping

| Amazon ECS | Kubernetes | Shared Concept |
|---|---|---|
| ECS cluster | Kubernetes cluster | Workload management environment |
| Task definition | Pod template | Container workload configuration |
| Running task | Pod | Executing workload unit |
| ECS service | Deployment and ReplicaSet | Desired workload count |
| Service discovery and load balancer integration | Service, DNS, Ingress, and Gateway API | Workload connectivity |
| AWS Fargate | EKS Fargate where supported | Managed workload compute |
| ECS service scaling | Deployment scaling and autoscaling controllers | Workload capacity management |

These mappings are conceptual rather than exact
one-to-one resource equivalents.

A Kubernetes Service primarily provides networking
and discovery capabilities.

An ECS service maintains a desired number of running
tasks and can integrate with networking and load
balancing services.

### 16.3 Operational Responsibilities

| Consideration | Amazon ECS | Kubernetes |
|---|---|---|
| Control plane | AWS-managed | Managed or self-managed |
| Compute | EC2 or Fargate | Nodes or supported managed compute |
| Configuration | ECS API and task definitions | Kubernetes API resources |
| Extensibility | AWS service integrations | Controllers, operators, and custom resources |
| Portability | Primarily AWS-oriented | Broad ecosystem with implementation dependencies |
| Operational complexity | Generally lower for AWS-native workloads | Depends on distribution and deployment model |

Managed control planes reduce infrastructure management
responsibilities but do not eliminate application
operations, security, monitoring, or cost management.

Kubernetes portability depends on workload dependencies,
storage implementations, networking, identity systems,
and cloud-specific integrations.

### 16.4 Reconciliation Comparison

The previous Day 4 ECS lab demonstrated automatic
replacement of a stopped service-managed task.

It also demonstrated manual service scaling from two
tasks to four tasks and back to two.

These experiments provided practical examples of
desired-state orchestration.

Kubernetes uses related reconciliation concepts through
controllers such as Deployments and ReplicaSets.

However, the ECS experiments do not constitute evidence
that Kubernetes workload reconciliation has been
functionally tested.

Kubernetes-specific replacement and scaling experiments
remain scheduled for the practical workload lab.

### 16.5 Platform Selection

Amazon ECS may be appropriate when an organization
prioritizes AWS-native integration and reduced
orchestration complexity.

Kubernetes may be appropriate when an organization
requires a broader orchestration ecosystem, custom
controllers, standardized Kubernetes APIs, or deployment
across different supported environments.

Platform selection should consider operational skills,
application requirements, infrastructure costs,
security, reliability, and organizational constraints.

Neither platform is universally superior.

## 17. Knowledge Assessment Results

### 17.1 Assessment Methodology

The Kubernetes fundamentals assessment evaluated
conceptual understanding through twenty technical
questions organized into four sections.

The assessment included architecture, troubleshooting,
workload management, networking, resource allocation,
security, and engineering decision scenarios.

The passing threshold was 80%.

### 17.2 Final Assessment Scores

| Assessment Section | Score | Percentage | Result |
|---|---:|---:|---|
| A - Architecture and control plane | 23/25 | 92% | Passed |
| B - Worker nodes and troubleshooting | 23/25 | 92% | Passed |
| C - Workloads and reconciliation | 23.5/25 | 94% | Passed |
| D - Networking and engineering decisions | 23/25 | 92% | Passed |
| Total | 92.5/100 | 92.5% | Passed |

All twenty questions were answered.

All four assessment sections passed.

The final score exceeded the passing threshold by
12.5 percentage points.

### 17.3 Demonstrated Knowledge

The assessment demonstrated understanding of:

- Kubernetes control-plane and worker-node responsibilities.
- API request processing and datastore quorum.
- Scheduling based on resource requests and constraints.
- Container runtime and networking interfaces.
- Container restart and Pod replacement behavior.
- Health probes and common troubleshooting scenarios.
- Deployment rollout strategies and limitations.
- ConfigMap and Secret consumption mechanisms.
- Workload controller selection.
- Native reconciliation and GitOps reconciliation.
- Service connectivity and EndpointSlice troubleshooting.
- Namespace security and resource management.
- ECS and Kubernetes architectural differences.

### 17.4 Areas for Continued Improvement

The assessment identified technical precision as the
primary area for continued development.

Important corrections included:

- High availability does not guarantee zero downtime.
- Existing workloads may continue during control-plane
  outages, but uninterrupted operation is not guaranteed.
- Loss of etcd quorum prevents consensus writes and
  linearizable reads.
- A replacement Pod is not guaranteed to become Running
  or Ready.
- Container restarts and Pod replacement are different
  recovery mechanisms.
- Node failure detection and eviction timings depend on
  configuration and controller behavior.
- Readiness failures normally affect endpoint readiness
  rather than necessarily removing endpoint addresses.
- Resource requests do not guarantee unconditional
  physical resource availability.
- Deployment progress deadline failures do not trigger
  automatic rollback by themselves.
- NetworkPolicy requires an enforcing networking
  implementation.
- GitOps drift correction depends on configuration.
- Kubernetes portability is conditional on workload
  and infrastructure dependencies.

These corrections will guide subsequent practical
exercises and interview preparation.

### 17.5 Checkpoint Assessment Record

| Checkpoint | Learning Outcome | Assessment Status |
|---|---|---|
| 1 | Introduction to Kubernetes | Passed after corrective assessment |
| 2 | Cluster architecture | Instruction completed; individual assessment skipped |
| 3 | Control-plane components | Passed after corrective instruction |
| 4 | Worker-node components | Passed |
| 5 | Kubernetes resource objects | Passed |
| 6 | Declarative configuration and reconciliation | Passed |
| 7 | Local environment assessment and preparation | Completed |
| 8 | Final fundamentals assessment | Passed at 92.5% |
| 9 | Documentation and GitHub verification | Documentation audit passed; publication pending |

The individual Checkpoint 2 assessment was explicitly
skipped.

The final fundamentals assessment included architecture
questions, but this does not retroactively change the
skipped assessment status.

### 17.6 Assessment Scope

This assessment was an instructor-led learning exercise.

It was not an official Kubernetes certification
examination.

The result establishes assessed conceptual understanding
within the scope of the learning program.

Practical Kubernetes workload administration competence
requires additional hands-on validation.

## 18. Security Considerations

### 18.1 Local API Exposure

The Kubernetes API was configured to use the host
loopback address:

    https://127.0.0.1:6550

This limits the intended host-side API listener exposure
compared with binding it to all host interfaces.

Loopback binding is not a substitute for authentication,
authorization, secure credentials, or host security.

### 18.2 Kubernetes Context Safety

The local cluster context is:

    k3d-cloud-lab

Kubernetes verification commands explicitly identify
this context to reduce the risk of targeting an
unintended cluster.

The current context should always be reviewed before
executing commands that modify infrastructure.

### 18.3 Local AWS Emulator Safety

Existing AWS-related exercises use the local Floci
endpoint:

    http://localhost:4566

The configured lab region is:

    us-east-1

AWS CLI exercises must explicitly specify the local
endpoint and region.

Real AWS infrastructure must not be targeted
unintentionally.

### 18.4 Credential and Data Protection

The following information must not be committed to
the repository:

- Real cloud access credentials.
- Kubernetes authentication tokens.
- Private keys and client certificates.
- Unredacted kubeconfig credentials.
- Database passwords.
- Application secrets.
- Persistent emulator data.
- Unnecessary sensitive diagnostic output.

The Floci persistent data directory is excluded through
the repository ignore configuration.

Kubernetes Secret objects require appropriate RBAC,
credential handling, and encryption-at-rest controls.

Encryption-at-rest configuration was not independently
verified for this local cluster.

### 18.5 Shared Infrastructure Risks

The Kubernetes cluster and existing Floci infrastructure
share Docker Desktop VM resources.

Resource exhaustion or host-level interruption may
affect both environments.

The Floci container also has access to the Docker
socket for its local infrastructure management.

Docker socket access is highly privileged and should
not be treated as a strong security isolation boundary.

This environment is intended for local learning rather
than production or multi-tenant operation.

### 18.6 Image and Supply Chain Considerations

The K3s server image was pinned to a specific version
tag for reproducibility.

Version tags do not provide the same immutability
guarantees as verified image digests.

Production environments should consider image provenance,
digest pinning, vulnerability scanning, trusted registries,
and controlled software update processes.

A comprehensive image supply chain audit was not
performed during this lab.

## 19. Limitations and Outstanding Validations

### 19.1 Kubernetes Functional Validation

| Validation Objective | Status |
|---|---|
| Kubernetes API connectivity | Verified |
| Client and server version compatibility | Verified |
| Node readiness | Verified |
| System Pod readiness | Verified |
| System Service object existence | Verified |
| Node and Pod metrics retrieval | Verified |
| Application Pod deployment | Pending |
| Deployment scaling | Pending |
| Kubernetes workload replacement | Pending |
| Rolling update and rollback | Pending |
| Application Service traffic forwarding | Pending |
| Functional DNS resolution | Pending |
| ConfigMap consumption | Pending |
| Persistent volume provisioning | Pending |
| NetworkPolicy enforcement | Not tested |
| Secret encryption at rest | Not verified |
| High availability and failover | Not configured |

A Ready node and healthy system Pods establish a
useful initial cluster readiness baseline.

They do not independently prove that every Kubernetes
subsystem or application workload operates correctly.

### 19.2 Infrastructure Recovery Exceptions

The earlier environment interruption was recovered
operationally with documented exceptions.

The standalone ECS task remained stopped.

Historical EC2 and ECS metadata inconsistencies,
RDS baseline limitations, and the exact interruption
root cause remained unresolved.

The selected recovery checks did not constitute a
complete infrastructure or data-integrity audit.

### 19.3 Resource Constraints

The host Data volume reported approximately 13 GiB
of available storage following Kubernetes provisioning.

The Docker VM retained approximately 2.42 GiB of
available memory at the measurement time.

These values are historical observations and may change
as workloads execute or storage consumption increases.

Future practical exercises should remain lightweight
and reassess resource availability before significant
additional provisioning.

### 19.4 Architectural Limitations

The cluster contains one K3s server and no dedicated
agent nodes.

Control-plane and workload responsibilities share
the same node and failure domain.

The environment does not provide production high
availability.

Multi-node scheduling, node failover, distributed
storage, and production disaster recovery cannot be
fully demonstrated with this topology.

### 19.5 Documentation Evidence Limitations

This documentation records observed command outputs,
historical measurements, conceptual instruction,
and engineering decisions.

Conceptual architecture diagrams describe component
relationships rather than exact packet paths or
implementation internals.

The documented installation and verification commands
are references to completed work.

They should not be interpreted as instructions to
recreate or modify the existing environment.

## 20. Final Results and Next Steps

### 20.1 Day 5 Results

| Objective | Result |
|---|---|
| Kubernetes fundamentals instruction | Completed |
| Control-plane architecture understanding | Assessed |
| Worker-node architecture understanding | Assessed |
| Kubernetes resource object understanding | Assessed |
| Declarative reconciliation understanding | Assessed |
| Local Kubernetes environment provisioning | Completed |
| Kubernetes API and node verification | Passed |
| System workload readiness | Passed |
| Resource metrics retrieval | Passed |
| Existing running infrastructure preservation | 8/8 containers |
| Final knowledge assessment | 92.5% |
| Documentation authoring | Completed |
| Final documentation audit | Passed (29/29 checks) |
| GitHub publication verification | Pending |

### 20.2 Engineering Outcomes

This lab established a foundation for practical
Kubernetes workload administration.

The local cluster was provisioned while retaining
the eight existing running Docker containers present
before Kubernetes installation.

The exercise also demonstrated the importance of:

- Explicit infrastructure targeting.
- Resource-aware provisioning.
- Separating desired state from observed state.
- Distinguishing infrastructure readiness from
  application availability.
- Preserving existing resources during new deployments.
- Documenting unresolved operational risks.
- Avoiding unsupported claims about recovery and
  application behavior.

### 20.3 Next Lab: Week 11 Day 6

The next scheduled lab focuses on practical Kubernetes
workload administration.

Planned learning activities include:

- kubectl resource management.
- Application Pod deployment.
- Deployment creation and scaling.
- Service configuration and connectivity.
- ConfigMap-based application configuration.
- Workload inspection and troubleshooting.

Practical validation will use the existing
k3d-cloud-lab context and remain subject to local
resource availability.

### 20.4 Week 11 Day 7

The following scheduled lab will compare ECS and
Kubernetes through a practical mini-project.

The comparison will build on the completed ECS
deployment lab and the Kubernetes workload exercises.

### 20.5 Completion Statement

Kubernetes fundamentals instruction, the final
knowledge assessment, and local cluster provisioning
have been completed.

The final documentation audit passed all 29 automated
checks, with no matching credential patterns detected.

Day 5 remains subject to Git commit, GitHub publication,
and remote verification.

Outstanding infrastructure recovery exceptions and
untested Kubernetes functionality remain documented
rather than being treated as resolved.

The next stage of the learning program will convert
the assessed conceptual knowledge into practical
Kubernetes administration experience.
