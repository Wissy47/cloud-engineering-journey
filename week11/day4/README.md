# Week 11 Day 4 — Amazon ECS Fundamentals and Deployment

## 1. Project overview

This lab demonstrates container orchestration using the ECS API exposed by Floci and actual NGINX containers running in Docker Desktop. The objective was to deploy a standalone task and a replica service, test automatic task replacement, manually scale the service from two to four replicas and back, and preserve existing infrastructure.

| Result | Evidence |
|---|---|
| Task definition | Revision 1 registered and inspected |
| Service deployment | Two running, HTTP-tested replicas |
| Automatic replacement | 15/15 agreed criteria passed |
| Manual scaling | 25/25 agreed criteria passed |
| Scaling HTTP probes | 22/22 successful responses |
| Protected workloads | 7/7 passed inspected continuity checks |
| Open incidents | Two reporting discrepancies |

All results are from a local emulator, not an AWS-hosted deployment. Observations were collected December 14–18, 2026 (UTC unless otherwise stated).

## 2. Learning objectives

- Distinguish clusters, task definitions, tasks and services.
- Understand Fargate configuration, desired state and replica scheduling.
- Validate control-plane state against actual container execution and HTTP responses.
- Demonstrate service reconciliation after a controlled task termination.
- Perform manual horizontal scaling and evaluate resource consumption.
- Investigate inconsistent infrastructure reporting without destructive remediation.

## 3. Technology stack

| Component | Configuration |
|---|---|
| Host | macOS, Apple Silicon M1, zsh |
| Emulator | Floci 2.1.0, hybrid storage |
| API endpoint | http://localhost:4566 |
| Region / simulated account | us-east-1 / 000000000000 |
| Runtime | Docker Desktop, Linux ARM64, engine 29.7.2 |
| Application | nginx:stable-alpine, observed NGINX 1.30.4 |
| Persistent storage | Repository-local `.floci-data` mounted at `/app/data`, ignored by Git |
| Runtime integration | Docker socket mounted in Floci |

Observed NGINX image ID: `sha256:dc5069ad14f19660b141b21236140b91656bf89bbc3e2417c70ae650cd66104c`. The tag is mutable; the recorded image ID is not a guarantee that a future pull resolves to the same image.

## 4. System architecture

```mermaid
flowchart TD
    CLI[AWS CLI] --> F[Floci localhost:4566]
    subgraph CP[Emulated ECS control plane]
      C[week11-day4-cluster]
      T[week11-day4-web revision 1]
      S[Replica service desired count 2]
      C --> S
      S --> T
    end
    F --> C
    subgraph DP[Actual Docker bridge runtime]
      A[NGINX replica 1 - 172.17.0.9]
      B[NGINX replica 2 - 172.17.0.10]
      O[Preserved standalone - 172.17.0.8]
      P[Temporary HTTP probe]
      P --> A
      P --> B
      P --> O
    end
    S --> A
    S --> B
    T -. historical standalone deployment .-> O
```

The standalone container remained functional after its ECS task metadata became undiscoverable. Docker bridge addresses are runtime observations, not stable service endpoints or native Fargate ENIs. No load balancer or service discovery was configured.

## 5. Infrastructure configuration

| Resource | Value |
|---|---|
| Cluster | `week11-day4-cluster` |
| Task definition | `week11-day4-web:1` |
| Service | `week11-day4-web-service` |
| Launch type / scheduling | FARGATE / REPLICA |
| Deployment controller | ECS |
| Requested deployment percentages | Minimum 100%, maximum 200%; not returned for independent verification |
| Task CPU / memory | 256 units (0.25 vCPU) / 512 MiB |
| Runtime platform | LINUX / ARM64 |
| Network mode requested | awsvpc |
| Container / port | web / 80 TCP |
| VPC | `vpc-default-us-east-1`, 172.31.0.0/16 |
| Service subnets | `subnet-default-us-east-1-a`, `subnet-default-us-east-1-b` |
| Security group | `sg-cc91596a82a224894`, `week11-day4-ecs-sg` |
| Ingress | TCP 80 from 172.31.0.0/16 |
| Egress | All IPv4 traffic |
| Public IP assignment | DISABLED |

The default VPC had three observed subnets (a, b, c), with CIDRs 172.31.0.0/20, 172.31.16.0/20 and 172.31.32.0/20 respectively. The main route table reported a local route and a default route to `igw-default`; actual gateway connectivity was not independently verified.

The original [task-definition.json](task-definition.json) was preserved. JSON syntax validation passed. SHA-256 at documentation review: `6cd8d91d3bb25e3644391e7c0436bd031e6801cc8aad01b21b25fe7d42cb083a`.

## 6. Implementation guide

> Reproduction instructions only. Do not rerun resource creation or scaling commands against the existing lab without reviewing current state and obtaining approval. Use an isolated local environment for a fresh reproduction. No real AWS credentials are required. Resource IDs will differ on a fresh deployment.

Prerequisites: running Floci with ECS/Docker integration, Docker Desktop, AWS CLI and Python 3. Run from the repository root. The following shell helper uses dummy credentials and explicitly targets the local endpoint on every invocation.

```bash
aws_local() {
  AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_SESSION_TOKEN= \
    aws --endpoint-url=http://localhost:4566 --region us-east-1 --no-cli-pager "$@"
}
python3 -m json.tool week11/day4/task-definition.json
aws_local ec2 describe-vpcs
aws_local ec2 describe-subnets --filters Name=vpc-id,Values=vpc-default-us-east-1
aws_local ec2 describe-security-groups --filters Name=vpc-id,Values=vpc-default-us-east-1
aws_local ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-default-us-east-1
aws_local ecs list-clusters
```

After confirming the default VPC and absence of conflicting resources, create the dedicated lab security group, capture its generated ID, and authorize the intended ingress.

```bash
SG_ID=$(aws_local ec2 create-security-group \
  --group-name week11-day4-ecs-sg \
  --description 'Security group for Week 11 Day 4 ECS NGINX lab' \
  --vpc-id vpc-default-us-east-1 --query GroupId --output text)
aws_local ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 80 --cidr 172.31.0.0/16
aws_local ec2 describe-security-groups --group-ids "$SG_ID"
aws_local ecs register-task-definition \
  --cli-input-json file://week11/day4/task-definition.json
aws_local ecs describe-task-definition --task-definition week11-day4-web:1
aws_local ecs create-cluster --cluster-name week11-day4-cluster
aws_local ecs describe-clusters --clusters week11-day4-cluster
```

These examples assume a fresh task definition family so revision 1 is the registered revision. On a different environment use the actual returned revision and subnet IDs. The helper is a documentation convenience; the original lab used explicit endpoint and region flags on individual commands.

## 7. Standalone task deployment

```bash
aws_local ecs run-task --cluster week11-day4-cluster \
  --task-definition week11-day4-web:1 --launch-type FARGATE --count 1 \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-default-us-east-1-a],securityGroups=[$SG_ID],assignPublicIp=DISABLED}"
```

Record the returned task ID and inspect it with `aws_local ecs describe-tasks --cluster week11-day4-cluster --tasks "$TASK_ID"` after assigning `TASK_ID` to the returned ID. Check failures, desired status, last status and container state.

Observed task ID: `7edd6eb6588543d5b7855ac66af980c1`. Docker container: `de6718ea52e8`. The task initially reported RUNNING, and Docker inspection confirmed a running NGINX container on the bridge network, with no published host port.

```bash
# Historical verification commands; substitute current IDs and IPs when reproducing.
docker ps --no-trunc
docker inspect --format '{{json .State}} {{json .NetworkSettings.Networks}}' de6718ea52e8
docker exec de6718ea52e8 wget -S -O - -T 5 http://127.0.0.1:80/
docker run --rm --name week11-day4-http-probe --network bridge --pull=never \
  --entrypoint wget sha256:dc5069ad14f19660b141b21236140b91656bf89bbc3e2417c70ae650cd66104c \
  -S -O - -T 5 http://172.17.0.8:80/
```

Both loopback and peer-container probes returned HTTP 200 with the NGINX welcome page (896 bytes). Access logs corroborated the requests. Host accessibility was not tested. The standalone metadata discrepancy is described in section 13.

## 8. ECS service deployment

```bash
aws_local ecs create-service --cluster week11-day4-cluster \
  --service-name week11-day4-web-service --task-definition week11-day4-web:1 \
  --desired-count 2 --launch-type FARGATE --scheduling-strategy REPLICA \
  --deployment-controller type=ECS \
  --deployment-configuration minimumHealthyPercent=100,maximumPercent=200 \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-default-us-east-1-a,subnet-default-us-east-1-b],securityGroups=[$SG_ID],assignPublicIp=DISABLED}"
aws_local ecs describe-services --cluster week11-day4-cluster --services week11-day4-web-service
aws_local ecs list-tasks --cluster week11-day4-cluster --service-name week11-day4-web-service --desired-status RUNNING
```

The service was created December 16 at 18:48:34.336 UTC. It progressed from desired 2/running 0 to desired 2/running 2/pending 0, with PRIMARY deployment `ecs-svc/2cf25f4a99384bd58cbbaa48b2385ce8` reporting COMPLETED. Both task records used revision 1.

| Initial task ID | Docker container | Bridge IP |
|---|---|---|
| `54af2aa50ff5449c924432d7dab204c9` | `058a4d7a9926` | 172.17.0.9 |
| `7ed7eb9fa4e645b1b68bf708c56e59c1` | `1bfb7cba06df` | 172.17.0.10 |

Both replicas returned HTTP 200 through loopback and a temporary peer probe. Docker labels correlated container identities with ECS task IDs. The standalone container was preserved. Deployment percentages, actual AZ placement and native awsvpc isolation were not independently verified.

## 9. Automatic task replacement — W11-D4-EXP-001

Hypothesis: stopping one service-owned task through the ECS API while desired count remains two should cause automatic replacement without manual task creation. The approved observation window was five minutes. Only the selected task could be intentionally disrupted.

```bash
# Historical experiment: do not rerun against the current service.
aws_local ecs stop-task --cluster week11-day4-cluster \
  --task 54af2aa50ff5449c924432d7dab204c9 \
  --reason 'W11-D4-EXP-001: Controlled task termination to verify automatic ECS service reconciliation'
aws_local ecs describe-services --cluster week11-day4-cluster --services week11-day4-web-service
aws_local ecs list-tasks --cluster week11-day4-cluster --service-name week11-day4-web-service --desired-status RUNNING
```

| Event (December 17 UTC) | Time |
|---|---|
| Old task ECS stoppedAt | 12:10:32.224 |
| Replacement ECS createdAt | 12:10:35.413 |
| Replacement ECS startedAt | 12:10:35.765 |
| Service count verified 2/2 | 12:12:55 |
| Replacement identity enumerated | 12:15:31 |
| Replacement loopback HTTP 200 | 12:44:30 |

Replacement task: `294d872ce66e4f048abaaa27acf57c0c`, Docker container `cf1c7fee6d06`. The original container was removed; its stopped task record remained discoverable. The replacement reused 172.17.0.9, retained revision 1 and passed loopback and peer HTTP tests. The surviving replica and protected infrastructure retained inspected identities and lifecycle properties.

**Result: 15/15 agreed acceptance criteria passed.** ECS-reported stop-to-start interval: 3.541 seconds. This is not application recovery time, MTTR or proof of zero downtime. The experiment demonstrates API-triggered reconciliation, not independent detection of a runtime crash.

## 10. Horizontal service scaling — W11-D4-EXP-002

The approved experiment changed desired count 2 → 4 → 2 with a five-minute control-plane observation window per operation. No manual RunTask, StopTask, force deployment or direct Docker termination was used during scaling.

```bash
# Historical scale-out operation; verify current state and obtain approval first.
aws_local ecs update-service --cluster week11-day4-cluster \
  --service week11-day4-web-service --desired-count 4
# Verify service, task identities, Docker runtime and HTTP before scaling in.
aws_local ecs describe-services --cluster week11-day4-cluster --services week11-day4-web-service
aws_local ecs list-tasks --cluster week11-day4-cluster --service-name week11-day4-web-service --desired-status RUNNING
# Historical scale-in operation.
aws_local ecs update-service --cluster week11-day4-cluster \
  --service week11-day4-web-service --desired-count 2
```

| Metric | Baseline | Scale-out | Scale-in |
|---|---:|---:|---:|
| Desired / running service tasks | 2/2 | 4/4 | 2/2 |
| Pending tasks at convergence | 0 | 0 | 0 |
| Discoverable running service tasks | 2 | 4 | 2 |
| Actual ECS Docker workloads | 3 | 5 | 3 |
| Enumerated running Docker containers | 9 | 11 | 9 |
| Protected non-service workloads | 7 | 7 | 7 |
| Task definition revision | 1 | 1 | 1 |
| Sampled HTTP successes | 6/6 | 10/10 | 6/6 |

| New task | Docker container | Bridge IP | ECS startedAt UTC | ECS stoppedAt UTC |
|---|---|---|---|---|
| `be5a430fa3d5474ea18098c62502ee09` | `f0095f7a1909` | 172.17.0.11 | Dec 17 21:42:06.402 | Dec 17 22:07:41.280 |
| `ac2b97ec725f4f3c8c8730e274dd17e9` | `8cc16a36b127` | 172.17.0.12 | Dec 17 21:42:06.625 | Dec 17 22:07:41.445 |

Scale-out began at 21:42:01 UTC; service convergence was verified by 21:43:09 (68 seconds). Scale-in began at 22:07:35 UTC; convergence was verified by 22:08:45 (70 seconds). Both operations met the five-minute control-plane window. The two additional tasks reported STOPPED with reason `Service scale-in` and exit code 0; their Docker containers were subsequently confirmed removed. The two baseline service tasks remained running. This does not establish a newest-task-first termination policy or graceful connection draining.

Scale-in initially returned rolloutState COMPLETED while running count was still four; subsequent inspection confirmed convergence. The rollout field alone was insufficient to verify desired state.

```mermaid
flowchart LR
    A[2 service replicas] -->|desired count 4| B[4 service replicas]
    B -->|desired count 2| C[2 service replicas]
    D[7 protected workloads] --- A
    D --- B
    D --- C
```

**Acceptance:** scale-out 10/10, scale-in 9/9, preservation 6/6; total 25/25. HTTP tests were sampled loopback and peer requests, not continuous availability monitoring or load testing.

## 11. Resource utilization analysis

| Metric | Baseline | Scale-out | Scale-in |
|---|---:|---:|---:|
| Declared service vCPU | 0.5 | 1.0 | 0.5 |
| Declared service memory (MiB) | 1024 | 2048 | 1024 |
| Observed service memory (MiB) | 15.101 | 29.730 | 15.128 |
| Sum of container memory (MiB) | 509.491 | 522.880 | 507.018 |
| Sum of Docker CPU percentages | 3.39% | 0.27% | 0.30% |
| Reported container PIDs | 238 | 258 | 238 |
| VM available memory (MiB) | 3018.86 | 2986.19 | 3012.95 |
| Swap used (MiB) | 0 | 0 | 0 |
| Host available storage (GiB) | 15 | 15 | 14 |
| Host filesystem utilization | 93% | 93% | 93% |
| Docker overlay available (GiB) | 187.9 | 187.9 | 187.9 |
| Docker overlay utilization | 11% | 11% | 11% |
| Docker total / active containers | 84/9 | 86/11 | 84/9 |

Measurement commands: `docker stats --no-stream`, `docker exec <container> cat /proc/meminfo`, `df -h`, `docker exec <container> df -h /`, and `docker system df`. Replace the placeholder with a running lab container ID.

Service memory decreased approximately 49.12% from scale-out to scale-in. Reported PID count returned to baseline. These are rounded snapshots of an idle workload; an overnight interval separates scale-out and post-scale-in resource measurements, so changes cannot be attributed exclusively to scaling. Docker CPU percentages are not percentages of total eight-CPU VM capacity.

Docker reported 46 images, 15 local volumes and 61 build-cache entries at all three stages. Reported storage sizes remained 6.781 GB (images), 12.52 GB (containers), 2.384 GB (volumes) and 3.923 GB (build cache). Their arithmetic sum is not unique physical disk usage. Logical Docker free space does not guarantee host physical capacity. Host storage remained the primary constraint; no pruning was performed.

## 12. Infrastructure preservation

| Protected workload | Container ID | PID before / after | Result |
|---|---|---|---|
| Standalone NGINX | `de6718ea52e8` | 6560 / 6560 | HTTP 200, preserved |
| EC2 instance 1 | `a05877ee87e7` | 6080 / 6080 | Running, preserved |
| EC2 instance 2 | `e1713f595dd8` | 6017 / 6017 | Running, preserved |
| Private PostgreSQL | `2ee9910f7bb6` | 5774 / 5774 | Running, preserved |
| PostgreSQL | `93171a0f8772` | 5682 / 5682 | Running, preserved |
| PostgreSQL v2 | `a0aa8ae622f0` | 5561 / 5561 | Running, preserved |
| Floci | `b32f9a177836` | 3909 / 3909 | Healthy, preserved |

Final detailed infrastructure inspection: December 18, 05:35:09 UTC. Full container IDs, image IDs, startup timestamps, network identities, addresses and port mappings matched the pre-scaling baseline. No unexpected changes were observed in the inspected properties. Floci reported five recent successful health checks and failing streak zero. EC2 SSH, database queries and persistent data integrity were not independently tested during this experiment.

## 13. Incident investigation

### W11-D4-ECS-001 — Standalone task metadata discrepancy

After an observed environment stop/start between December 14 and 15, the original standalone task was absent from ListTasks and DescribeTasks while its original Docker container remained present and functional. Cluster running count remained one higher than discoverable running task count throughout subsequent experiments (3 vs 2, 5 vs 4, 3 vs 2).

Investigation compared container lifecycle timestamps, Floci startup logs, persisted ECS files, task API responses and HTTP probes. Cluster and task definition metadata were retained. No dedicated ECS task instance storage file was found within the inspected directory scope. The evidence suggests task metadata was not retained or reconstructed, but does not establish the implementation mechanism or exact restart trigger.

Disposition: preserve the original container; use separately verified service task identities and Docker inventory. No restart, manual storage edit or deletion was performed. Root cause unresolved.

### W11-D4-ECS-002 — Docker aggregate count discrepancy

| Source | Baseline | Scale-out | Scale-in |
|---|---:|---:|---:|
| docker info running count | 11 | 13 | 11 |
| docker ps enumerated running count | 9 | 11 | 9 |
| docker system df active count | 9 | 11 | 9 |
| Difference | 2 | 2 | 2 |

Baseline inspection of all 84 containers found 9 running, 72 exited and 3 created. The created containers were historical EC2 forwarders with startup port-allocation errors; no evidence established that they caused the aggregate discrepancy. Individual state inspection and enumeration corroborated the working inventory, but all Docker commands share the same engine as a data source.

Disposition: preserve all historical resources and use enumerated identities for experiment acceptance. Root cause unresolved; no common cause with incident 001 established.

## 14. Security and production considerations

- Use immutable image digests and scan images for vulnerabilities.
- Configure task execution roles for required execution features and least-privilege task roles for application AWS access.
- Configure application health checks, centralized logs, metrics and alarms.
- Use appropriate private networking, outbound connectivity and narrowly scoped security groups. Real Fargate tasks without public IPs need an appropriate route to external image registries (for example, NAT for Docker Hub over IPv4).
- Consider an ALB, target health checks, multi-AZ placement and connection draining for HTTP availability.
- Configure Application Auto Scaling policies, capacity bounds and cooldowns based on measured demand. This lab tested manual scaling only.
- Protect Docker socket access and persistent emulator data; the socket provides powerful control of the local runtime.

## 15. Emulator and testing limitations

The ECS API reported FARGATE and awsvpc, but actual containers used Docker bridge networking. Inspected CPU shares, NanoCPUs, CPU period/quota, memory limit and memory swap were zero; native Fargate resource enforcement was not demonstrated. Peer HTTP traffic succeeded from the Docker bridge despite the declared ingress CIDR being 172.31.0.0/16; native security group enforcement cannot be inferred. Actual AZ placement, native ENIs and deployment percentages were not independently verified. Task metadata persistence across a restart remains unresolved.

No production throughput, external load balancing, continuous availability, zero downtime, automatic scaling policy behavior or exact application readiness/recovery time was demonstrated. The recorded timing values are local observations, not AWS service-level guarantees. Host storage measurements are rounded and the last observed available capacity was 14 GiB. Both incidents remain open.

## 16. Final results and lessons learned

The lab demonstrated that desired state must be verified against actual state, that a running task is not necessarily a healthy application, and that infrastructure counts should be cross-checked against individual identities. Controlled changes require a baseline, explicit acceptance criteria, protected workloads, a bounded observation window and a recovery plan. The approved recovery approach was to stop further changes and investigate anomalies; any rollback or destructive remediation required separate approval. No rollback was necessary.

Final verified service: two running revision-1 tasks, `294d872ce66e4f048abaaa27acf57c0c` and `7ed7eb9fa4e645b1b68bf708c56e59c1`. Both returned HTTP 200, as did the preserved standalone container. The two practical experiments passed all 40 combined acceptance criteria within their agreed scope.

The scale-out knowledge assessment, final scaling interview assessment (6.9.10), and final service deployment assessment (6.10) were explicitly skipped, not passed. Practical completion does not imply assessment completion or production certification.

Repository publication and remote verification are separate final steps and are not claimed by this document.
