# Week 11 Day 7 — Comparative Container Orchestration: Amazon ECS vs. Kubernetes

**Cloud Engineering Journey | Week 11 capstone lab | Wisdom Ighofose**

**Lab date:** 27 December 2026 (UTC)

**Environment:** Local AWS emulation with Floci and Kubernetes with k3d/K3s on Apple Silicon

**Scope:** Deployment, service networking, scaling, controlled failure, recovery and operational comparison

## 1. Project Overview

This lab compares two approaches to running and managing the same containerized web application: Amazon Elastic Container Service (ECS), exercised through the local Floci emulator, and Kubernetes, exercised through a real single-node K3s cluster running in k3d.

The work builds directly on the [Day 4 ECS lab](../day4/README.md), [Day 5 Kubernetes fundamentals](../day5/README.md), and [Day 6 Kubernetes deployment and networking lab](../day6/README.md). Rather than disrupt those workloads, the experiment introduced separately named Day 7 resources and left the existing infrastructure running.

The new ECS Service and Kubernetes Deployment each began with two instances of the same digest-pinned ARM64 NGINX application. Both were scaled to three instances, returned to two, and tested through controlled recovery experiments. Application responses, runtime identities, controller state, networking, resource controls and repository integrity were inspected before and after the changes.

**Outcome:** Both local orchestration paths converged to their requested replica counts and restored their isolated workloads after authorized failures. Kubernetes additionally demonstrated a stable internal Service endpoint, readiness-aware endpoint membership and container restart within an existing Pod. Floci accepted ECS task definitions and service-management operations but did not demonstrate all the runtime controls expected of production AWS Fargate.

| Result | Recorded observation |
| --- | --- |
| Common application | NGINX 1.30.4, ARM64, identical document checksum |
| Preliminary connectivity | 9/9 logical HTTP checks on existing Day 4 and Day 6 workloads |
| Preliminary Service distribution | 20/20 tagged requests; both Day 6 backends served traffic |
| Standardized workload | Two ECS tasks and two Kubernetes Pods, all serving the expected content |
| Scaling | 45/45 logical application checks across four scaling experiments |
| Controlled recovery | 28/28 sampled application probes across three experiments |
| Final cross-platform audit | 9/9 application connectivity/content checks; protected workloads retained |
| Final desired state | Two Day 7 ECS tasks; two Day 7 Kubernetes Pods; all seven manifests unchanged |

The reported checks refer to individual experiment-defined logical checks. Some checks made separate HTTP calls to inspect status and body; the counts are not a single global count of HTTP requests. These observations are not performance benchmarks or production availability guarantees.

## 2. Business Problem and Objectives

A team deploying a stateless web application needs more than a running container. It must be able to reproduce application configuration, discover healthy instances, change capacity without unnecessary replacement, and recover from failures while preserving unrelated services.

This lab evaluates how each platform addresses those needs and where additional components or operational controls are required.

Objectives:

- Establish comparable application and host baselines.
- Use declarative configuration and a common pinned image.
- Verify application behavior, not merely successful API responses.
- Compare direct instance access with stable Service-based discovery.
- Observe scale-out, scale-in and desired-state reconciliation.
- Distinguish task replacement, Pod replacement and container restart.
- Verify CPU and memory settings against actual runtime evidence.
- Preserve existing infrastructure and document emulator-specific limitations.
- Develop an evidence-based platform selection recommendation.

## 3. Skills Demonstrated

| Skill | Practical evidence |
| --- | --- |
| Infrastructure isolation | Dedicated ECS cluster/security group and Kubernetes namespace; explicit target verification |
| Container image management | Identical declared digest, repository digest/runtime image and ARM64 verification |
| AWS CLI | Task definition registration, ECS cluster and Service creation, task inspection, desired-count changes and stop-task |
| Kubernetes CLI | Deployment, ReplicaSet, Pod, Service and EndpointSlice inspection; dry-run validation, scaling and recovery |
| Linux runtime inspection | Process identity, cgroup v2 controls, container IDs, exit status and runtime architecture |
| Networking | Docker bridge, Pod IPs, ClusterIP, DNS, direct and Service-mediated HTTP |
| Reliability | Tagged request correlation, controlled failure injection, polling and post-recovery verification |
| Observability | API status, application checksums, access logs, events, Docker statistics and Metrics API |
| Configuration integrity | SHA-256 checks, JSON validation, scoped Git inspection and preserved history |

## 4. Technology Stack

| Component | Observed version or configuration |
| --- | --- |
| Host | MacBook Air (MacBookAir10,1), Apple M1, 8 CPU cores, 8 GiB RAM |
| macOS | 26.1 (25B78) |
| Docker | 29.7.2, Linux ARM64 engine, 8 vCPUs, 4,106,604,544 bytes memory (~3.825 GiB) |
| AWS emulator | Floci, running locally; healthy container |
| AWS CLI | 2.36.40 |
| Kubernetes CLI | kubectl v1.36.1 |
| k3d | v5.9.0 |
| K3s | v1.35.5+k3s1 |
| Kubernetes runtime | containerd 2.2.3-k3s1 |
| NGINX | 1.30.4 (Alpine 3.24.1), Day 7 common application |
| Python | 3.13.0 |
| Git | 2.39.3 (Apple Git-146) |
| Diagnostics | curl, nslookup, Docker inspect/stats, kubectl logs/events/top, SHA-256 |

The original shell reported x86_64 under Rosetta 2; a physical ARM64 host and native ARM64 Docker/Kubernetes workload architecture were verified separately. Shell architecture did not imply AMD64 containers.

## 5. Lab Environment and Safety Boundaries

All AWS API operations in this lab were directed explicitly to the local emulator, not a live AWS account.

| Boundary | Value |
| --- | --- |
| Local AWS endpoint | `http://localhost:4566` |
| Local account | `000000000000` |
| Region | `us-east-1` |
| Kubernetes context | `k3d-cloud-lab` |
| Kubernetes API | `https://127.0.0.1:6550` |
| Node | `k3d-cloud-lab-server-0`, Ready, ARM64 |
| Day 7 ECS cluster | `week11-day7-cluster` |
| Day 7 Kubernetes namespace | `week11-day7` |
| Protected ECS resources | Day 4 cluster, Service, task identities and security group |
| Protected Kubernetes resources | Day 6 namespace, Deployment, Service, ReplicaSets and existing Pods |
| Git baseline | `main`, Day 6 commit `0a3b462724a485e509b769860fcd3ce91722bc38` |

The Docker inventory initially contained ten running outer containers: two k3d containers, two Day 4 ECS application containers, two emulated EC2 containers, three emulated RDS containers and Floci. Creating two Day 7 ECS tasks raised this to twelve. Kubernetes workloads execute through containerd inside the k3d server and are not individually listed as outer Docker containers.

Safety controls included exact resource names and identities, a collision check, local endpoint/account checks, bounded polling, limited replica counts, manifest hashes, and protection of prior-day resources. Failure injections were explicitly approved and limited to Day 7.

A dedicated namespace and cluster are administrative boundaries, not evidence of complete security or network isolation. The lab had only one Kubernetes node and one physical host. No actual AWS resources were provisioned.

## 6. System Architecture

The following diagram shows the local execution architecture, not an AWS production network.

```mermaid
flowchart TB
    H["Apple Silicon MacBook Air"]
    H --> D["Docker Desktop Linux ARM64 VM"]
    D --> F["Floci: localhost:4566"]
    D --> C["k3d cloud-lab"]
    F --> E["Day 7 emulated ECS Service"]
    E --> T1["NGINX task 1"]
    E --> T2["NGINX task 2"]
    C --> N["Single K3s node / containerd"]
    N --> K["Day 7 namespace"]
    K --> DEP["Deployment"]
    DEP --> RS["ReplicaSet"]
    RS --> P1["NGINX Pod 1"]
    RS --> P2["NGINX Pod 2"]
    K --> S["ClusterIP Service"]
    S --> P1
    S --> P2
    F --> L4["Protected Day 4 ECS"]
    N --> L6["Protected Day 6 Kubernetes"]
```

Both new paths use a shared pinned image reference. Floci exposes an ECS-compatible API and creates Docker containers for the emulated tasks. Kubernetes uses the K3s API server and controllers to manage Pods through containerd. Identical application content provides a useful functional comparison, but the sibling Docker and nested Kubernetes execution paths are not equivalent infrastructure for benchmarking.

## 7. ECS and Kubernetes Component Mapping

| Amazon ECS concept | Kubernetes concept | Important distinction |
| --- | --- | --- |
| Cluster | Cluster | Both organize workloads; the managed ECS/Fargate model differs from this local emulation |
| Task definition | Pod template within a Deployment | Defines containers and resources; versioning and rollout models differ |
| Task | Pod | Each is a scheduling/lifecycle unit that may contain multiple containers |
| ECS Service | Deployment + ReplicaSet | Both maintain desired instance count; a Kubernetes Service does not itself create Pods |
| Load balancer/Service Connect/service discovery | Service + EndpointSlices and DNS | ECS requires a separately configured traffic/discovery path; no such endpoint was provisioned here |
| Container health check | Liveness probe (partly comparable) | Kubernetes readiness is separately modeled; ECS health evaluation was not demonstrated by this emulator |
| Task CPU and memory | Container requests and limits (not identical) | Scheduler reservations, task sizing and enforcement differ |
| Service desired count | Deployment replica count | Controller reconciliation adds or removes workload instances |
| Task replacement | Pod replacement | New resource and runtime identities can be created |
| Task definition revision | Deployment/ReplicaSet revisions | Not interchangeable identifiers; scaling alone did not create a new revision here |

## 8. Repository Structure

```text
week11/
├── day4/
│   ├── README.md
│   └── task-definition.json
├── day6/
│   ├── README.md
│   ├── deployment.yaml
│   ├── pod.yaml
│   └── service.yaml
└── day7/
    ├── README.md
    ├── ecs/
    │   └── task-definition.json
    └── kubernetes/
        ├── namespace.yaml
        ├── deployment.yaml
        └── service.yaml
```

Day 7 artifacts:

- [ECS task definition](ecs/task-definition.json)
- [Kubernetes namespace](kubernetes/namespace.yaml)
- [Kubernetes Deployment](kubernetes/deployment.yaml)
- [Kubernetes Service](kubernetes/service.yaml)

These four configuration files are the reproducible workload definitions. ECS cluster, security group and Service were created using AWS CLI; they are not separate infrastructure-as-code manifests in this repository. Live IDs, addresses and recovery outcomes in this document are historical evidence, not fixed inputs for another run.

## 9. Infrastructure Configuration

### ECS task definition and Service

| Setting | Configuration |
| --- | --- |
| Family/revision | `week11-day7-web:1` |
| Cluster | `week11-day7-cluster` |
| Service | `week11-day7-web-service` |
| Launch type | FARGATE (emulated) |
| Network mode | `awsvpc` (declared) |
| Runtime platform | Linux / ARM64 |
| Task CPU / memory | 256 CPU units (0.25 vCPU) / 512 MiB (declared) |
| Container | `web`, essential, TCP 80 |
| Desired count | 2 |
| Health check | Local HTTP curl, interval 5s, timeout 2s, retries 3, start period 10s |
| VPC | `vpc-default-us-east-1`, 172.31.0.0/16 |
| Subnets | `subnet-default-us-east-1-a`, `subnet-default-us-east-1-b` |
| Public task IP | Disabled (requested) |
| Security group | `week11-day7-ecs-sg`, `sg-5ce4c6be545646c1b` |
| Ingress | TCP 80 from 172.31.0.0/16 only |
| Egress | Default allow all IPv4 (0.0.0.0/0) |

Registration validated all 13 expected task-definition properties and returned ACTIVE revision 1. Cluster validation passed 6/6 and security group validation passed 7/7. The Service reported two running tasks and zero pending; the requested deployment configuration was minimum healthy percent 100 and maximum percent 150, but those values were not independently returned in the observed Service description.

Health-check configuration was accepted by the emulator, but task health was null and Docker health-check configuration was absent. Consequently, the lab relied on explicit application probes and cannot claim that ECS health checks, Fargate resource enforcement, VPC networking or security-group filtering operated like production AWS.

### Kubernetes configuration

| Setting | Configuration |
| --- | --- |
| Namespace | `week11-day7` |
| Deployment | `nginx-deployment` |
| Replicas | 2 |
| Selector | `app=nginx-deployment,lab=week11-day7` |
| RollingUpdate | `maxSurge: 1`, `maxUnavailable: 0` |
| Rollout timing | `minReadySeconds: 5`, `progressDeadlineSeconds: 120` |
| Revision history | 3 |
| Image pull policy | Never (local image must exist) |
| CPU request / limit | 100m / 250m |
| Memory request / limit | 128Mi / 512Mi |
| Readiness probe | HTTP / on named port http; initial delay 2s; interval 5s; timeout 2s; failures 3 |
| Liveness probe | HTTP / on named port http; initial delay 10s; interval 5s; timeout 2s; failures 3 |
| Restart policy | Always |
| Termination grace period | 30 seconds |
| Security | Service account token automount disabled; RuntimeDefault seccomp; privileged mode disabled; privilege escalation disabled |
| Service | `nginx-service`, ClusterIP, TCP 8080 to named target port http (80) |
| Session affinity | None |
| Publish not-ready addresses | false |

The live application was validated against server-side dry-run output and ownership/health checks (22/22). A missing last-applied annotation warning occurred because the existing resources had been created without that client-side apply annotation. Dry-run did not persist the annotation.

### Common application identity

```text
docker.io/library/nginx@sha256:dc5069ad14f19660b141b21236140b91656bf89bbc3e2417c70ae650cd66104c
```

Both paths ran NGINX 1.30.4 on ARM64 and served an 896-byte document whose SHA-256 was:

```text
201cd1bf3d32e7f5fd8aa22c6de5370852fe03fb654ee22d345dd82f16a246a0
```

A declared image reference, repository digest, OCI index/manifest digest and local runtime image/config ID represent different identity layers. The emulator normalized the Docker Config.Image value to a digest-only string; the runtime image and repository digest were checked rather than falsely treating that formatting difference as a wrong image.

## 10. Deployment and Reproduction Instructions

> These are reproduction instructions for a fresh, authorized local lab, not commands to rerun on the completed environment. Do not recreate or delete existing workloads, use a live AWS account, or substitute another Kubernetes context. Check local capacity and resource-name collisions before any mutation. The final audit below records the already completed run.

### 10.1 Confirm the local targets

From the repository root, use an explicitly local wrapper. Dummy credentials below are for the emulator only.

```bash
awslocal() {
  AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_SESSION_TOKEN= \
    AWS_PROFILE= AWS_DEFAULT_PROFILE= AWS_PAGER="" AWS_EC2_METADATA_DISABLED=true \
    aws --endpoint-url http://localhost:4566 --region us-east-1 "$@"
}
k() { kubectl --context k3d-cloud-lab "$@"; }

test "$(awslocal sts get-caller-identity --query Account --output text)" = 000000000000
test "$(kubectl config current-context)" = k3d-cloud-lab
test "$(k config view --minify -o jsonpath='{.clusters[0].cluster.server}')" = https://127.0.0.1:6550
git status --short --branch
docker ps
k get nodes -o wide
awslocal ecs list-clusters
awslocal ecs list-task-definitions --family-prefix week11-day7-web
awslocal ec2 describe-security-groups --filters Name=group-name,Values=week11-day7-ecs-sg
k get namespaces
python3 -m json.tool week11/day7/ecs/task-definition.json >/dev/null
```

Stop if any safety assertion fails, a Day 7 name already exists, the endpoint is not local, or unexpected workload changes are present. These commands assume Day 7 manifests are available and the pinned NGINX image is already present in Docker and the K3s node image cache.

Verify the cache before deployment:

```bash
docker image inspect docker.io/library/nginx@sha256:dc5069ad14f19660b141b21236140b91656bf89bbc3e2417c70ae650cd66104c
docker exec k3d-cloud-lab-server-0 ctr \
  --address /run/k3s/containerd/containerd.sock \
  --namespace k8s.io images list
```

If the required image is absent from the node, obtain/import the asserted digest with appropriate authorization and verify the exact reference before applying the manifests. Do not change the pinned reference or recreate the cluster to work around the cache. The local image policy does not prove Floci performs no registry access.

### 10.2 Provision the isolated ECS workload

After the safety and collision checks, register the task definition and create the dedicated cluster and security group. Verify the target default VPC and both subnets first.

```bash
awslocal ecs register-task-definition \
  --cli-input-json file://week11/day7/ecs/task-definition.json
awslocal ecs create-cluster --cluster-name week11-day7-cluster

awslocal ec2 describe-vpcs --vpc-ids vpc-default-us-east-1
awslocal ec2 describe-subnets --subnet-ids \
  subnet-default-us-east-1-a subnet-default-us-east-1-b

SG_ID=$(awslocal ec2 create-security-group \
  --group-name week11-day7-ecs-sg \
  --description "Security group for Week 11 Day 7 isolated ECS lab" \
  --vpc-id vpc-default-us-east-1 --query GroupId --output text)
awslocal ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 80 --cidr 172.31.0.0/16

awslocal ecs create-service --cluster week11-day7-cluster \
  --service-name week11-day7-web-service \
  --task-definition week11-day7-web:1 --desired-count 2 \
  --launch-type FARGATE \
  --deployment-configuration minimumHealthyPercent=100,maximumPercent=150 \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-default-us-east-1-a,subnet-default-us-east-1-b],securityGroups=[$SG_ID],assignPublicIp=DISABLED}"
```

In a fresh emulator, verify that registration returned revision 1 before using that revision. For a different isolated run use the actual returned task-definition ARN. Record the created security group ID; do not reuse the historical ID above.

Inspect the actual state and verify application content inside each mapped Day 7 Docker container.

```bash
awslocal ecs describe-services --cluster week11-day7-cluster \
  --services week11-day7-web-service
awslocal ecs list-tasks --cluster week11-day7-cluster \
  --service-name week11-day7-web-service --desired-status RUNNING
docker ps --format '{{.ID}} {{.Names}} {{.Status}}'
```

### 10.3 Provision the isolated Kubernetes workload

Only on a fresh target without the Day 7 namespace:

```bash
k create -f week11/day7/kubernetes/namespace.yaml
k apply --dry-run=server -f week11/day7/kubernetes/deployment.yaml
k apply --dry-run=server -f week11/day7/kubernetes/service.yaml
k apply -f week11/day7/kubernetes/deployment.yaml
k apply -f week11/day7/kubernetes/service.yaml
k -n week11-day7 rollout status deployment/nginx-deployment --timeout=120s
k -n week11-day7 get deployment,rs,pod,svc,endpointslice -o wide
```

If the namespace and resources already exist, inspect their UIDs, live specifications, ownership and ready endpoints rather than applying a second deployment blindly. This is how the existing Day 7 application was verified during the recorded run.

### 10.4 Verify the data plane

Example commands, using actual container/Pod names and IPs from fresh inventories. Execute one request per instance or desired service path and compare its status, body length and checksum. The following read-only sample tests use a Pod within the Day 7 namespace:

```bash
k -n week11-day7 exec deployment/nginx-deployment -- \
  curl --noproxy '*' -fsS --max-time 5 http://nginx-service:8080/ |
  shasum -a 256
k -n week11-day7 get endpointslice \
  -l kubernetes.io/service-name=nginx-service -o wide
```

For each ECS container identified from its task ARN, use `docker exec` with `curl --noproxy '*' -fsS --max-time 5 http://127.0.0.1:80/` and hash the response. A pipe should be executed with pipefail or checked separately to avoid accepting errors from curl.

Do not run scaling or failure tests until the exact initial workload identities are verified and the experiment is authorized. Sections 14–17 record the original experiments rather than providing an unattended destructive script.

## 11. Standardized Workload Baseline

The earlier Day 4 and Day 6 workloads were first inspected to establish an honest comparison. Their NGINX versions differed (1.30.4 vs. 1.31.11), even though the default page checksum matched. Day 7 therefore used separate replicas with the same pinned application digest.

| Baseline property | Day 7 ECS | Day 7 Kubernetes |
| --- | --- | --- |
| Desired / running or available | 2 / 2 | 2 / 2 |
| Pending | 0 | Both Pods Running and Ready |
| NGINX and architecture | 1.30.4, aarch64 | 1.30.4, aarch64 |
| HTTP connectivity | Each task responded correctly | Both Pods and Service responded correctly |
| Restarts | 0 per container | 0 per Pod |
| CPU / memory configuration | 256 / 512 declared per task | Requests 100m / 128Mi; limits 250m / 512Mi |
| Actual cgroup CPU quota | `max 100000` | `25000 100000` |
| Actual cgroup memory maximum | `max` | `536870912` bytes |
| Initial outer Docker inventory | 12 total after ECS creation | No additional outer container per Pod |

Initial isolated workload identities:

| Instance | Address | Identity |
| --- | --- | --- |
| ECS task A | 172.17.0.11 | `9d74123e80fa45f49e8af7f48fbd5f2e` |
| ECS task B | 172.17.0.10 | `cb64ae184124475c824b05d81dc83638` |
| Kubernetes Pod A | 10.42.0.21 | `nginx-deployment-ccdf955c5-lr5cz` |
| Kubernetes Pod B | 10.42.0.20 | `nginx-deployment-ccdf955c5-vzpnj` |
| Kubernetes Service | 10.43.72.163:8080 | `nginx-service` |

ECS Service creation converged in approximately 13 seconds as observed in the provisioning stage. The original Kubernetes application creation log did not provide a reliable end-to-end convergence measurement; subsequent verification confirmed both Pods healthy and their creation timestamps. Initial provisioning times were not compared as a benchmark.

## 12. Application Networking and Service Discovery

### Emulated ECS networking

```mermaid
flowchart LR
    F["Floci on Docker bridge"] --> A["Task A: direct IP:80"]
    F --> B["Task B: direct IP:80"]
    A <-->|"Internal HTTP"| B
    X["Declared awsvpc / security group"] -.-> F
```

The initial Day 4 ECS workloads and Floci shared the Docker bridge network (172.17.0.0/16 addresses were observed). ECS tasks had no published host ports. Direct loopback and cross-container requests verified actual application connectivity. The Day 7 tasks also used Docker bridge addresses. The declared VPC CIDR (172.31.0.0/16), subnets, public IP setting and security group were verified as emulator API configuration, not as enforced data-plane behavior.

No Application Load Balancer, Service Connect endpoint or Cloud Map discovery configuration was deployed. A client accessing a direct task IP needs to rediscover replacement tasks; this test did not establish a stable ECS frontend.

### Kubernetes Service networking

```mermaid
flowchart LR
    C["In-cluster client"] --> DNS["CoreDNS: 10.43.0.10"]
    DNS -.->|"Resolves name"| VIP["nginx-service:8080"]
    C -->|"HTTP"| VIP
    E["Ready EndpointSlice membership"] -.->|"Informs routing"| VIP
    VIP --> A["Pod A:80"]
    VIP --> B["Pod B:80"]
```

The Day 7 Service resolved to `10.43.72.163:8080`, and selected Pods with both labels `app=nginx-deployment` and `lab=week11-day7`. The namespace-qualified DNS name was `nginx-service.week11-day7.svc.cluster.local`. The backend port was 80. EndpointSlice membership was verified against Pod identities and readiness.

The earlier Day 6 Service retained `10.43.200.121:8080`. Preliminary testing passed 4 ECS loopback/cross-container checks and 5 Kubernetes direct-Pod, ClusterIP, short-name and fully qualified DNS checks (9/9 total). An nslookup short-name command also returned NXDOMAIN for some search candidates while resolving the correct namespace-qualified name; curl succeeded using both forms. That diagnostic exit code was investigated rather than labeled as a Service outage.

Fresh Day 7 connectivity checks included direct task/Pod access and Service access, including namespace-qualified DNS from an in-cluster client. The Day 7 Kubernetes connectivity stage passed 8/8 logical tests. No network policies were deployed to demonstrate deny rules between namespaces.

For temporary local access, the Day 6 lab showed that a Service port-forward listens on loopback and selects a backend Pod. It is not equivalent to load balancing across all replicas and was not used as evidence of Service traffic distribution.

## 13. Service Traffic Distribution

Before creating isolated workloads, a controlled read-only experiment sent 20 uniquely tagged requests from the existing Day 6 standalone Pod to the Day 6 Service.

- Destination: `nginx-service:8080` in namespace `week11-day6`.
- Experiment ID: `w11d7-dist-20261227T071114Z-39652`.
- Each request contained the experiment ID and a unique sequence number.
- Each returned HTTP 200 with an 896-byte body.
- Backend NGINX logs were filtered by experiment ID and reconciled with the client sequence set.

| Backend | IP | Requests | Share |
| --- | --- | ---: | ---: |
| nginx-deployment-5b5f97f9c9-4dzlg | 10.42.0.17 | 15 | 75% |
| nginx-deployment-5b5f97f9c9-bxr5j | 10.42.0.19 | 5 | 25% |
| **Total** | | **20** | **100%** |

```text
Backend 1  ███████████████  15
Backend 2  █████             5
```

All 20 sequence numbers occurred once; no missing, duplicate or unexpected sequence was identified. This establishes that both ready backends served traffic through the Service in that sample. It does not establish strict round-robin behavior, statistical fairness, or the particular dataplane selection algorithm. It also does not describe Day 7 backend distribution or prove equivalent ECS load balancing.

## 14. Horizontal Scaling and Reconciliation

Both Day 7 workloads were initially set to two instances, increased to three, then restored to two. Each mutation was scoped to the isolated Service or Deployment; prior-day workloads were checked after each experiment.

```mermaid
flowchart LR
    A["Desired 2 / observed 2"] --> B["Set desired to 3"]
    B --> C["Controller creates one instance"]
    C --> D["3 healthy instances"]
    D --> E["Set desired to 2"]
    E --> F["Controller removes one instance"]
    F --> G["2 healthy instances"]
```

| Experiment | Desired transition | Observed convergence | Application checks |
| --- | --- | ---: | ---: |
| ECS scale-out | 2 → 3 | 11s | 13 counted probes + 2 cross-task cases |
| ECS scale-in | 3 → 2 | 10s | 5 counted probes + 2 cross-task cases |
| Kubernetes scale-out | 2 → 3 | 9s | 12/12 |
| Kubernetes scale-in | 3 → 2 | 6s | 11/11 |
| Total | Restored to 2 per platform | Not aggregated | 45/45 logical checks |

### ECS scale-out

The ECS Service desired count was changed to three using `ecs update-service --desired-count 3` on the isolated Day 7 cluster and Service. At elapsed 1, 5 and 8 seconds, the Service reported two running tasks; at 11 seconds it reported three running and zero pending.

The new task was `7d6b05b9d5a2406e9197344496205000` at 172.17.0.12. Both original tasks remained, the task-definition revision and Service deployment ID remained the same, and outer Docker count increased from 12 to 13.

All 13 counted probes and both additional cross-task connectivity cases passed.

### ECS scale-in

The desired count was returned to two. At elapsed 1 and 6 seconds the Service reported three running tasks, although the desired-running task list had already changed by the second poll. By 10 seconds the Service counted two running and zero pending.

Task `9d74123e80fa45f49e8af7f48fbd5f2e` was selected for scale-in and reached STOPPED with exit code 0; its running Docker container was removed. Tasks `cb64ae184124475c824b05d81dc83638` and `7d6b05b9d5a2406e9197344496205000` survived with their runtime identities intact. Outer Docker count returned to 12. Five counted probes and both additional cross-task cases passed.

The observed choice of a removed task is not a general ECS task-selection guarantee. The five counted scale-in probes were before/after probes; they do not establish uninterrupted access throughout the transition.

### Kubernetes scale-out

The isolated Deployment was scaled to three with `kubectl --context k3d-cloud-lab -n week11-day7 scale deployment/nginx-deployment --replicas=3`.

| Elapsed | Ready | Available |
| ---: | ---: | ---: |
| 0s | 2 | 2 |
| 3s | 3 | 2 |
| 6s | 3 | 2 |
| 9s | 3 | 3 |

The new Pod was `nginx-deployment-ccdf955c5-8rq9p` at 10.42.0.22 (UID `19fe443f-cceb-4210-91eb-eec967e32249`). Its ready state preceded its available state, consistent with the configured minimum readiness duration. All three Pods became ready endpoints. Original Pods, ReplicaSet, Service and EndpointSlice identities were preserved. All 12 probes passed.

### Kubernetes scale-in

The replica count was restored to two. At 1 second the Deployment still reported three available replicas while the Service had two ready endpoints. By 6 seconds both had converged to two.

The scale-out Pod was removed; the two original Pod/runtime identities survived. No new ReplicaSet or rollout revision was required. All 11 probes passed, and Service identity was unchanged. Restoring the replica count also restored agreement with the declarative replica setting; the manifests themselves were never edited.

The ECS and Kubernetes timings use different polling intervals and convergence conditions. These single local runs do not establish that one production platform scales faster or handles more traffic.

## 15. Task-Level Recovery — ECS

**Experiment:** EXP-REC-001

**Authorized action:** Stop one Day 7 ECS task while the Service desired count remained two.

**Mechanism:** ECS Service reconciliation.

```mermaid
flowchart LR
    A["ECS Service wants 2 tasks"] --> B["Stop selected task"]
    B --> C["1 running, desired still 2"]
    C --> D["Service starts replacement task"]
    D --> E["2 running / 0 pending"]
    E --> F["Verify new task and survivor"]
```

The preflight confirmed exactly the intended Day 7 tasks, their Docker mappings, two healthy application responses, protected workloads and unchanged manifests. The scoped operation used `ecs stop-task` with experiment reason `EXP-REC-001 controlled Day 7 recovery experiment`.

| Evidence | Observation |
| --- | --- |
| Stopped task | `7d6b05b9d5a2406e9197344496205000`, 172.17.0.12 |
| Stopped runtime | Old running container absent afterward; task STOPPED, exit 0 |
| Surviving task | `cb64ae184124475c824b05d81dc83638`, 172.17.0.10 |
| Replacement task | `bb8b6b81bb6c499288143f6aa8438913`, 172.17.0.11 |
| Service counts | Desired 2; observed running 1 then 2; pending 0 at convergence |
| Observed recovery | 8.8 seconds, including polling and verification |
| Probes | 8/8 (2 before, 2 during, 4 after) |
| Infrastructure | Exactly one runtime replaced; 12 outer Docker containers restored |

The surviving task and its runtime identity were preserved. The replacement had a new task ARN, container identity and address. The task definition and Service deployment remained unchanged.

This demonstrated local Service-level task-count reconciliation after an explicit stop. It did not test automatic ECS replacement following a failed container health check or the availability of a stable load-balanced endpoint.

## 16. Pod-Level Recovery — Kubernetes

**Experiment:** EXP-REC-002

**Authorized action:** Gracefully delete one Day 7 Pod by its verified identity.

**Mechanism:** ReplicaSet reconciliation under the Deployment.

The selected Pod was `nginx-deployment-ccdf955c5-vzpnj` (UID `2ecf6e0f-7666-45d9-80bc-81763f6c8571`, IP 10.42.0.20). The survivor, `nginx-deployment-ccdf955c5-lr5cz` (IP 10.42.0.21), was protected. The Deployment desired count did not change.

| Elapsed | Ready | Available | Ready Service endpoints |
| ---: | ---: | ---: | ---: |
| 0.18s | 1 | 1 | 1 |
| 3.65s | 2 | 1 | 2 |
| 6.95s | 2 | 2 | 2 |

A replacement Pod `nginx-deployment-ccdf955c5-h5n72` appeared with UID `107f11d9-479d-41c5-b146-1718a89a28d0` and IP 10.42.0.23. It was owned by the same ReplicaSet; the Service and EndpointSlice identities were unchanged and the backend membership changed from 10.42.0.20 to 10.42.0.23.

**Observed recovery:** 7.97 seconds (three polls plus verification). **Application probes:** 10/10 (3 before, 3 during, 4 after). The stable Service IP remained `10.43.72.163`.

This is resilience against a Pod-level deletion, not proof of recovery from node failure or a multi-AZ outage. Metrics API samples for the new Pod were initially delayed; Ready status and direct HTTP verification were available independently.

## 17. Container-Level Recovery — Kubernetes

**Experiment:** EXP-REC-003

**Authorized action:** Send SIGTERM to NGINX PID 1 inside the verified replacement Day 7 container.

**Mechanism:** kubelet/container runtime restart under `restartPolicy: Always`.

```mermaid
flowchart TB
    A["Kubernetes workload failure"] --> B{"What failed?"}
    B -->|"Pod deleted"| C["ReplicaSet creates new Pod"]
    C --> D["New UID, IP and container ID"]
    B -->|"Container process exits"| E["kubelet restarts container"]
    E --> F["Same Pod UID and IP; new container ID"]
    D --> G["Service endpoint reconciliation"]
    F --> G
    G --> H["Verify readiness and application"]
```

The same Pod from EXP-REC-002 was targeted. Its identity and process isolation were checked immediately before the controlled signal.

| Field | Before | After |
| --- | --- | --- |
| Pod | nginx-deployment-ccdf955c5-h5n72 | Same |
| UID | 107f11d9-479d-41c5-b146-1718a89a28d0 | Same |
| IP | 10.42.0.23 | Same |
| Container ID prefix | 72739836bdea | abb4cf79ee1f |
| Restart count | 0 | 1 |
| Deployment / ReplicaSet | Existing | Unchanged |
| Service / EndpointSlice | Existing | Unchanged |

Previous container termination was recorded with exit code 0 and reason Completed; the new container started successfully. The observed recovery took 10.15 seconds and three polls. All 10 sampled HTTP probes passed (3 before, 3 during, 4 after).

The Pod's ready endpoints remained at two in the sampled snapshots, but a Warning event recorded a readiness probe connection reset. This is direct evidence of a transient readiness-probe failure despite no sampled client HTTP failures. It would therefore be incorrect to claim proven zero downtime.

The restart followed process exit and the Always restart policy. This was not an experiment that induced or demonstrated a liveness-triggered restart specifically.

### Recovery result summary

| Experiment | Replacement scope | Time | Probes passed |
| --- | --- | ---: | ---: |
| EXP-REC-001 | ECS task and Docker container | 8.8s | 8/8 |
| EXP-REC-002 | Kubernetes Pod and container | 7.97s | 10/10 |
| EXP-REC-003 | Container inside same Kubernetes Pod | 10.15s | 10/10 |
| **Total** | | | **28/28** |

Ten additional successful probes were recorded in the recovery baseline before these experiments; the final audit included nine separate successful checks. No sampled client probe failures were recorded in the three recovery experiments.

## 18. Resource Consumption and Runtime Enforcement

Observed cgroup v2 settings were inspected inside the containers rather than inferred solely from configuration.

| Runtime control | Emulated ECS Day 7 | Kubernetes Day 7 |
| --- | --- | --- |
| Declared CPU | 256 task CPU units | 100m requested; 250m limit |
| `cpu.max` | `max 100000` | `25000 100000` |
| `cpu.weight` | 100 | 17 |
| Declared memory | 512 MiB task memory | 128Mi requested; 512Mi limit |
| `memory.max` | `max` | `536870912` (512 MiB) |

The measured ECS cgroups did not enforce the declared task CPU and memory limits in this Floci run. This is an emulator/runtime limitation, not a conclusion about production Fargate. Kubernetes exposed the configured CPU quota and memory limit. A `max` setting does not mean the machine has unlimited physical capacity.

### Sampled application memory during scaling

| Platform and measurement source | Initial 2 | Scaled to 3 | Restored 2 |
| --- | ---: | ---: | ---: |
| ECS, summed Docker stats (MiB) | 14.949 | 23.386 | 15.196 |
| Kubernetes, summed Metrics API (MiB) | 15 | 22 | 14 |

Kubernetes application CPU samples were 7m, 24m and 12m across the same scaling sequence. Node memory samples were 771, 778 and 779 MiB. At the final audit, Day 7 ECS containers used approximately 15.016 MiB combined in Docker stats; Day 7 Kubernetes Pods used 14 MiB combined in the Metrics API, with 3m combined CPU. The node reported 356m CPU and 766 MiB memory, and the macOS memory-pressure report showed 33% system-wide memory free.

These are low-load, point-in-time samples. Docker stats and Kubernetes Metrics API account for usage differently and sample at different times. Host memory pressure and other running workloads varied. Neither the memory figures nor the observed convergence timings support a causal efficiency, cost, throughput or performance ranking.

## 19. Engineering Findings

The following findings consolidate the evidence across the baseline, scaling and recovery stages. They distinguish observations from inference.

| ID | Finding | Evidence / qualification |
| --- | --- | --- |
| F01 | A successful API call is not application validation. | Registration/creation was followed by runtime, HTTP and checksum checks. |
| F02 | The original workloads were not version-matched. | Day 4 NGINX 1.30.4; Day 6 deployed NGINX 1.31.11. |
| F03 | The isolated workloads had a common application baseline. | Same pinned image reference, ARM64, version and document hash. |
| F04 | Floci's observed ECS data plane used Docker bridge. | Direct task IPs; not demonstrated production awsvpc or security-group enforcement. |
| F05 | Kubernetes Service provided stable addressing. | Same ClusterIP and Service UID through scaling/deletion; endpoint membership changed. |
| F06 | Both Day 6 backends served Service traffic. | 15 versus 5 tagged requests, complete sequence reconciliation; no fairness guarantee. |
| F07 | Scaling did not require a new application revision. | Same ECS task-definition revision/deployment ID; same Kubernetes ReplicaSet. |
| F08 | Both controllers reconciled their desired count. | Four scale operations converged, all 45 logical application checks passed. |
| F09 | ECS replaced a stopped task. | New ARN, runtime and address; survivor retained; desired count unchanged. |
| F10 | Kubernetes replaced a deleted Pod. | New Pod UID/IP, same Deployment/ReplicaSet and stable Service. |
| F11 | A container can restart without replacing the Pod. | Same UID/IP, new container ID and restart count 1. |
| F12 | Readiness and availability differ. | Scale-out/recovery polls showed ready count ahead of available count. |
| F13 | Configuration is not proof of resource enforcement. | ECS cgroups unlimited in observed emulator; K8s limits present in cgroups. |
| F14 | Sparse probes cannot prove uninterrupted service. | Zero sampled client failures, but readiness reset event during container restart. |
| F15 | Cross-checking state sources matters. | Day 4 cluster aggregate showed five running tasks while Service/task/Docker evidence showed two active application tasks; cause not proven. |
| F16 | Isolation and integrity checks limit blast radius. | Original Day 4 and Day 6 identities preserved; seven manifest hashes unchanged. |

The Day 4 aggregate inconsistency was accompanied by historical exited Docker containers (exit code 255). This suggests a possible mismatch between cluster-level accounting and actual currently running tasks, but the emulator's internal cause was not established. No resource restart or cleanup was performed simply to make the aggregate agree.

## 20. Platform Selection Decision Matrix

The choice between ECS and Kubernetes depends on an organization's requirements, skills, existing infrastructure, ecosystem and operating model. The table is an engineering recommendation, not a measured AWS pricing or performance comparison.

| Scenario | Prefer | Reason / trade-off |
| --- | --- | --- |
| Small AWS-focused team delivering a stateless web service | ECS with Fargate | Potentially simpler managed compute and AWS integration; fewer Kubernetes objects to operate |
| AWS-centric ecommerce application with a standard HTTP frontend | ECS with Fargate and ALB | Managed AWS service networking and load balancing can reduce platform operations |
| Organization requiring Kubernetes APIs across environments | Kubernetes (e.g., EKS) | Consistent Kubernetes workload definitions and ecosystem; greater operational responsibility |
| Internal platform engineering team with diverse workloads and controllers | Kubernetes | Extensible primitives, policies, operators and workload patterns |
| Application without a strong portability requirement | Evaluate ECS first when AWS is already the operating environment | Lower platform complexity may be more valuable than portability |
| Multi-cloud or hybrid application platform | Evaluate Kubernetes first | Common orchestration API is valuable, but cloud networking, storage and IAM still require adaptation |

In this project, ECS was effective for basic task provisioning, scaling and Service reconciliation in the local emulator. Kubernetes provided directly verifiable Service discovery, readiness-aware endpoint management, runtime resource enforcement and a distinct container-restart lifecycle. No conclusion about production AWS availability, cost, latency, or managed-service parity follows from this local comparison.

## 21. Troubleshooting and Lessons Learned

| Issue | Investigation and resolution |
| --- | --- |
| Optional Docker health field absent | A Go-template accessing Config.Healthcheck failed. Inspect JSON and handle absent/null fields; do not assume a health check is installed. |
| K3s CLI cache command unavailable | `k3s crictl` and `k3s ctr` were not exposed as expected in the local environment. Use the available direct ctr client with the K3s socket and k8s.io namespace. |
| Short-name DNS diagnostic returned NXDOMAIN | Other search-suffix candidates failed while the correct FQDN resolved and curl succeeded. Report partial diagnostic behavior and validate the application path. |
| Namespace was already populated | The empty-namespace assertion halted; inspect existing resource UIDs, ownership, timestamps and specifications rather than redeploy. |
| Missing last-applied annotation | Server-side dry-run produced an apply warning. Compare resulting specs without persisting a patch or disturbing working resources. |
| Pinned image validation false alarm | Compare the declared full image reference separately from Docker's normalized Config.Image, runtime ID and RepoDigests. |
| Inconsistent ECS aggregate counters | Compare Service-level desired/running/pending counts, task ARNs and actual Docker inventory. Treat the cluster aggregate discrepancy as unresolved. |
| Metrics for a newly created Pod delayed | Distinguish workload readiness from metrics collection timing; use status, direct HTTP and events while waiting for Metrics API data. |
| Transient readiness warning during restart | Recorded reset event demonstrates why application probes must be combined with events and why sparse sampling cannot prove zero downtime. |
| Rosetta shell architecture mismatch | Check hardware capability, process translation, image platform and workload architecture independently. |
| Markdown-rendered URLs in pasted commands | Use plain literal URLs inside fenced shell commands; avoid copying displayed link markup into zsh. |

Key lesson: a safe operational workflow is preflight → narrow authorized mutation → observe controller state → verify actual data-plane response → audit identities → verify configuration integrity. A failure message can be useful diagnostic evidence even when subsequent application tests pass.

## 22. Emulator and Experimental Limitations

- This was a local Floci-compatible ECS workflow, not an actual AWS Fargate deployment. ECS API acceptance is not evidence of production scheduler, ENI, security group, health-check, IAM or resource-enforcement behavior.
- AWS resources were emulated. No paid cloud infrastructure was created or measured.
- The Kubernetes cluster used one node and one physical host; it cannot demonstrate node redundancy, availability-zone failover or a production control-plane SLA.
- Both platforms shared an 8 GiB laptop and a memory-limited Docker VM, with unrelated workloads consuming resources.
- NGINX served a small static document. There was no sustained load test, stateful workload, TLS test, storage-failure experiment or production capacity study.
- Polling frequencies and convergence conditions differed. Reported times include observation delays and verification overhead, not exact failure-to-recovery latency or statistically representative benchmarks.
- Probes were sparse and primarily validated status and content. No sampled failures do not imply proven continuous availability.
- The ECS endpoint used direct task addresses. No managed load balancer or discovery frontend was deployed; no ECS traffic distribution comparison was possible.
- Kubernetes namespaces did not demonstrate enforceable network isolation; a cross-namespace client was used to verify connectivity.
- No real Fargate/EKS pricing, autoscaling policy evaluation, production network-policy enforcement or cloud IAM/RBAC audit was performed in this comparative lab.
- No forced node loss, involuntary infrastructure failure, memory exhaustion, failed liveness check or production-scale rolling deployment was tested here.
- Raw terminal transcripts informed these results but are not included as extra repository artifacts. This README records selected outputs, identities, measurements and limitations.

## 23. Production Readiness Recommendations

For a production workload, move from locally verified behavior to platform-specific architecture, threat modeling and measured reliability targets.

```mermaid
flowchart TB
    U["Users"] --> A["Public entry point: TLS / WAF as required"]
    A --> B["Load balancer"]
    B --> C{"Selected platform"}
    C --> E["AWS ECS service on Fargate"]
    C --> K["Kubernetes / Amazon EKS"]
    E --> E1["Private task across AZs"]
    E --> E2["Private task across AZs"]
    K --> K1["Ingress / Service to Pod across nodes"]
    K --> K2["Pod on separate node / AZ"]
    E1 --> O["Central logs, metrics, traces and alerts"]
    E2 --> O
    K1 --> O
    K2 --> O
```

*Conceptual alternatives only; not provisioned or tested in the lab.*

Recommended improvements:

- Use infrastructure as code for networking, ECS cluster/Service, policies, load balancing and Kubernetes delivery. Store environment-specific parameters separately from application manifests.
- Use digest-pinned images, image scanning, controlled registries, signed artifacts and an explicit promotion/rollback workflow.
- Configure private networking, narrowly scoped inbound/outbound rules, TLS and an appropriate public or internal load balancer. Validate traffic policies in the real deployment target.
- Apply least-privilege AWS IAM, ECS task/execution roles and Kubernetes RBAC/workload identity; manage secrets outside source control.
- Choose health/readiness checks that reflect application dependencies and validate their failure thresholds. Configure startup probes where appropriate.
- Use multiple availability zones/nodes, disruption controls, topology spread and sufficient replica capacity for reliability objectives.
- Configure ECS Service Auto Scaling or Kubernetes HPA using workload-appropriate metrics; test scale behavior and saturation under representative load.
- Define SLOs, continuous synthetic checks, alert routing and operational runbooks. Measure latency, error rate, throughput and recovery distributions under repeatable conditions.
- Test resource enforcement, image retrieval, deployment rollback and failure recovery on actual production-like infrastructure before claiming equivalence with this lab.
- Estimate cloud costs separately using the chosen region, workload shape, traffic and operational requirements.

## 24. Final Infrastructure Verification and Manifest Integrity

At the final infrastructure audit (2026-12-27T11:21:02Z), both isolated workloads had returned to the approved two-instance state.

| Resource | Final state |
| --- | --- |
| Day 4 ECS Service | 2 desired / 2 running / 0 pending; original task identities preserved |
| Day 7 ECS Service | 2 desired / 2 running / 0 pending; surviving task and replacement |
| Day 6 Kubernetes Deployment | 2/2 available; all four original Day 6 Pods preserved |
| Day 7 Kubernetes Deployment | 2/2 ready, up-to-date and available |
| Day 7 Service | ClusterIP 10.43.72.163:8080; two ready endpoints |
| Running outer Docker containers | 12, including all ten pre-Day-7 running identities |
| Final application checks | 9/9 passed (four ECS content checks and five Kubernetes HTTP/content checks) |

Final Day 7 task and Pod membership:

| Instance | Final address | Restart count |
| --- | --- | ---: |
| ECS `cb64ae184124475c824b05d81dc83638` | 172.17.0.10 | 0 |
| ECS `bb8b6b81bb6c499288143f6aa8438913` | 172.17.0.11 | 0 |
| Kubernetes `nginx-deployment-ccdf955c5-lr5cz` | 10.42.0.21 | 0 |
| Kubernetes `nginx-deployment-ccdf955c5-h5n72` | 10.42.0.23 | 1 |

The original Day 7 Kubernetes namespace, Deployment, ReplicaSet, Service and EndpointSlice UIDs were retained:

| Resource | UID |
| --- | --- |
| Namespace | 33de2b67-d4d5-4129-afcd-77b81eb96ce4 |
| Deployment | c114fe51-642a-4add-84d5-52613d1e9209 |
| ReplicaSet | 2318841a-f49a-4687-b1c6-1414fcee55d7 |
| Service | 3f95c846-1534-4cc6-9fad-72ce3e1b891d |
| EndpointSlice | 10d3169f-2b29-4923-bed3-b4da5c1768e5 |

The protected Day 6 Service retained IP 10.43.200.121 and its original identity. The two Day 4 ECS tasks and their container identities also remained intact. Identity/running-state checks on the other pre-existing Docker containers do not constitute application-level validation of all EC2/RDS workloads.

All seven protected and new manifests passed SHA-256 verification through the final audit and documentation preflight. Run the following from the repository root to check the exact recorded bytes:

```bash
shasum -a 256 -c <<'CHECKSUMS'
98ca0f6175cdd27ea56f93086f227e27522ff32bdaf47476cf3c085768e66453  week11/day7/ecs/task-definition.json
ae81e78da6f3693fa0035671130a5ff8adc02e702dc11863be0435a9af6da919  week11/day7/kubernetes/namespace.yaml
9296f866cf63507539551da86ea3e7271552469761a4f139ce4afd9ebb97b9a9  week11/day7/kubernetes/deployment.yaml
6bf564b0ca63efcff2387e3a22debb406455643247196dffd3b2578e7ec4f29e  week11/day7/kubernetes/service.yaml
237c9b85ec494b4d117bcad1decf3ddcf661136fd73a934ce979647ae80fccef  week11/day6/deployment.yaml
c525d56b47d1e952bfdb315a94f61478590d7c4663c5b0d15f05cb300c175779  week11/day6/pod.yaml
b8cd7a447cd6982c3150d5bbbfb87c8b8db09e590960b0dad87d642d2cce7e41  week11/day6/service.yaml
CHECKSUMS
```

The documentation preflight at 11:25:23 UTC confirmed the Day 6 commit as both local and live remote main, no tracked or staged changes, exactly four new Day 7 manifests, valid ECS JSON and no Day 7 README collision. No infrastructure mutation was performed during documentation preflight.

## 25. Conclusion

This capstone demonstrates a disciplined container orchestration comparison rather than a simple deployment exercise. By standardizing the application, protecting existing infrastructure and validating actual behavior at each stage, the lab established evidence for desired-state reconciliation, horizontal scaling, Service networking, task replacement, Pod replacement, and container restart.

The most important result is the difference between **configured intent and observed behavior**. ECS task definitions declared health checks and resource sizing, while the local emulator did not demonstrate those runtime controls. Kubernetes exposed corresponding runtime limits and readiness-managed service endpoints, but its single-node architecture and sparse observations do not prove production resiliency.

Both Day 7 workloads ended in their intended two-instance state. The final data-plane audit, manifest integrity checks and protected-resource identity checks passed. The lab provides a reproducible foundation for selecting an orchestration model and designing more rigorous, production-like workload validation.

---

Part of the [Cloud Engineering Journey](https://github.com/Wissy47/cloud-engineering-journey) — Week 11: container orchestration, networking and operational reliability.
