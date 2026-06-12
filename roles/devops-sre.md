# DevOps / SRE Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> Linux, networking, containers, Kubernetes, CI/CD, observability, and incident response.

---

## Interview rounds

| Round | Topics |
|-------|--------|
| Linux & scripting | Commands, permissions, processes |
| Networking | TCP/IP, DNS, load balancing |
| Containers & K8s | Docker, orchestration, troubleshooting |
| CI/CD | Pipelines, deployment strategies |
| SRE principles | SLIs, SLOs, error budgets, on-call |
| Troubleshooting | Live debugging scenarios |
| Behavioral | [Behavioral](../behavioral/README.md) |

---

## Linux (35 questions)

| # | Question |
|---|----------|
| 1 | File permissions: chmod, chown |
| 2 | Process states and signals |
| 3 | kill vs kill -9 |
| 4 | top vs htop — reading output |
| 5 | Find process using a port |
| 6 | Disk usage analysis (du, df) |
| 7 | Inode exhaustion |
| 8 | Soft link vs hard link |
| 9 | Cron job syntax |
| 10 | systemd unit files |
| 11 | journalctl for log analysis |
| 12 | grep, awk, sed — common patterns |
| 13 | Pipe and redirect operators |
| 14 | Environment variables |
| 15 | /etc/passwd and /etc/shadow |
| 16 | sudo configuration |
| 17 | SSH key-based authentication |
| 18 | SSH tunneling (local/remote) |
| 19 | iptables basics |
| 20 | SELinux vs AppArmor |
| 21 | Mount points and fstab |
| 22 | LVM basics |
| 23 | strace and ltrace |
| 24 | lsof use cases |
| 25 | netstat vs ss |
| 26 | tcpdump basics |
| 27 | Memory analysis: free, vmstat |
| 28 | OOM killer |
| 29 | ulimit and file descriptors |
| 30 | Namespaces and cgroups |
| 31 | Load average interpretation |
| 32 | iostat and iotop |
| 33 | Log rotation (logrotate) |
| 34 | Package management: apt/yum |
| 35 | Troubleshoot "disk full" incident |

---

## Networking (25 questions)

| # | Question |
|---|----------|
| 1 | OSI model layers |
| 2 | TCP vs UDP |
| 3 | TCP three-way handshake |
| 4 | DNS resolution flow |
| 5 | HTTP vs HTTPS |
| 6 | TLS handshake |
| 7 | Load balancing: L4 vs L7 |
| 8 | Reverse proxy vs forward proxy |
| 9 | CDN — how it works |
| 10 | NAT and PAT |
| 11 | Subnetting CIDR notation |
| 12 | VLAN basics |
| 13 | VPN types |
| 14 | Firewall rules |
| 15 | DDoS mitigation |
| 16 | BGP basics |
| 17 | Anycast |
| 18 | WebSocket vs HTTP |
| 19 | gRPC vs REST |
| 20 | Service mesh (Istio) overview |
| 21 | Network troubleshooting methodology |
| 22 | curl debugging flags |
| 23 | traceroute interpretation |
| 24 | DNS record types (A, CNAME, MX, TXT) |
| 25 | HTTP status codes for ops |

---

## Docker & Kubernetes (35 questions)

| # | Question |
|---|----------|
| 1 | Docker image vs container |
| 2 | Dockerfile best practices |
| 3 | Multi-stage builds |
| 4 | Docker networking modes |
| 5 | Docker volumes vs bind mounts |
| 6 | Docker Compose use cases |
| 7 | Container registry management |
| 8 | Image scanning for vulnerabilities |
| 9 | Kubernetes architecture |
| 10 | Pod, Deployment, Service, Ingress |
| 11 | ConfigMap vs Secret |
| 12 | StatefulSet vs Deployment |
| 13 | DaemonSet use cases |
| 14 | Horizontal Pod Autoscaler |
| 15 | Resource requests and limits |
| 16 | Liveness vs readiness probes |
| 17 | Rolling update vs recreate |
| 18 | kubectl debugging commands |
| 19 | Pod stuck in Pending — troubleshoot |
| 20 | CrashLoopBackOff — diagnose |
| 21 | NetworkPolicy |
| 22 | RBAC in Kubernetes |
| 23 | Helm charts basics |
| 24 | PersistentVolume and PVC |
| 25 | etcd role |
| 26 | Control plane components |
| 27 | kubelet responsibilities |
| 28 | Service types: ClusterIP, NodePort, LoadBalancer |
| 29 | Ingress controller |
| 30 | Namespace isolation |
| 31 | PodDisruptionBudget |
| 32 | Init containers |
| 33 | Sidecar pattern |
| 34 | Kubernetes security best practices |
| 35 | Cluster upgrade strategy |

---

## CI/CD (20 questions)

| # | Question |
|---|----------|
| 1 | CI vs CD vs CD (continuous deployment) |
| 2 | Pipeline stages: build, test, deploy |
| 3 | GitHub Actions workflow syntax |
| 4 | Jenkins pipeline basics |
| 5 | GitLab CI/CD |
| 6 | Artifact management |
| 7 | Environment promotion |
| 8 | Blue-green deployment |
| 9 | Canary deployment |
| 10 | Feature flags in deployment |
| 11 | Rollback strategies |
| 12 | Infrastructure as Code (Terraform) |
| 13 | Ansible vs Terraform |
| 14 | GitOps with ArgoCD/Flux |
| 15 | Secrets management in CI |
| 16 | Pipeline security (SAST, DAST) |
| 17 | Container image tagging strategy |
| 18 | Monorepo CI challenges |
| 19 | Test parallelization |
| 20 | Deployment approval gates |

---

## SRE & Observability (25 questions)

| # | Question |
|---|----------|
| 1 | SLI, SLO, SLA definitions |
| 2 | Error budget concept |
| 3 | Toil reduction strategies |
| 4 | Incident response process |
| 5 | Postmortem/blameless culture |
| 6 | On-call best practices |
| 7 | Runbook design |
| 8 | Monitoring vs observability |
| 9 | Three pillars: logs, metrics, traces |
| 10 | Prometheus metrics types |
| 11 | Grafana dashboards |
| 12 | Alerting best practices |
| 13 | Alert fatigue mitigation |
| 14 | Distributed tracing (Jaeger, Zipkin) |
| 15 | Log aggregation (ELK, Loki) |
| 16 | APM tools overview |
| 17 | Capacity planning |
| 18 | Disaster recovery planning |
| 19 | RTO and RPO |
| 20 | Chaos engineering |
| 21 | Game days |
| 22 | Reliability review process |
| 23 | Service level indicators for APIs |
| 24 | Latency percentiles (p50, p99) |
| 25 | Site reliability during peak traffic |

---

## Best resources

| Resource | Link |
|----------|------|
| **DevOps Exercises** | [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) |
| Google SRE Book | [sre.google/books](https://sre.google/books/) |
| Kubernetes docs | [kubernetes.io/docs](https://kubernetes.io/docs/) |
| Cloud guide | [cloud.md](./cloud.md) |
