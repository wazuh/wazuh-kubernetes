# Requirements

This page outlines the prerequisites and resource requirements for deploying Wazuh on Kubernetes. Ensure your cluster meets these requirements before proceeding with the deployment.

## Prerequisites

### Kubernetes Cluster

- A running Kubernetes cluster
- `kubectl` command-line tool configured to communicate with your cluster
- `kustomize` v4 or higher for applying manifests (built into kubectl 1.21+)

### Storage Class

A StorageClass must be configured in your cluster to provision persistent volumes for Wazuh components:

- **Local environments**: Uses local storage provisioners (e.g., `microk8s.io/hostpath`, `k8s.io/minikube-hostpath`)
- **Amazon EKS**: Requires Amazon EBS CSI driver with appropriate IAM role configuration

For EKS deployments using Kubernetes 1.23 or higher, you must configure an IAM role for the Amazon EBS CSI driver. Refer to the [AWS documentation](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) for detailed instructions.

The `wazuh-volumes` StorageClass in `envs/eks` uses the Amazon EBS CSI driver (`ebs.csi.aws.com`) with encrypted `gp3` volumes. Without the driver, the PersistentVolumeClaims stay `Pending`.

## Network ports

The Wazuh manager pods listen on the following ports:

- `1517/TCP`: Agent communication and enrollment for Wazuh 5.x agents. Since 5.0.0 the agent enrolls over the same HTTPS channel it uses to report, so this is the only port a 5.x agent needs. Served by every manager node (master and workers) through the `wazuh-agents` Service.
- `1514/TCP`: Agent communication for Wazuh 4.x agents (legacy `remoted`). Kept for backward compatibility, not used by 5.x agents. Served by the worker nodes through the `wazuh-events` Service.
- `1515/TCP`: Agent enrollment for Wazuh 4.x agents (`wazuh-authd`). Kept for backward compatibility, not used by 5.x agents. Served by the master node through the `wazuh-registration` Service.
- `55000/TCP`: Wazuh API, served by the master node through the `wazuh-api` Service.
- `1516/TCP`: Cluster communication between manager nodes. Only needed between the manager pods, never exposed outside the cluster.

Ports `1517`, `1514` and `1515` are published outside the cluster by the Traefik ingress controller, which forwards them as raw TCP. Traefik takes no part in the encryption, so a 5.x agent validates the manager certificate end to end over `1517`.

## Resource Requirements

### Minimum Cluster Resources

Production environments may require additional CPU, memory, and storage depending on the workload and number of monitored agents.

#### EKS

The `envs/eks` pods request 4.7 CPU units and 9.5 Gi of memory, and the cluster's system pods (VPC CNI, EBS CSI driver, CoreDNS, kube-proxy) request more on top of that. To deploy Wazuh on Kubernetes on AWS EKS, the cluster nodes should have at least the following resources in total:

- 8 CPU units
- 16 Gi of memory

Each Wazuh manager pod requests a full CPU unit, so the node size matters as well as the total. For example, 4 nodes of 2 vCPU and 8 GiB (`t3a.large`) or 2 nodes of 4 vCPU and 16 GiB (`t3a.xlarge`). On 3 nodes of 2 vCPU a manager pod stays `Pending`.

#### Locally

The `envs/local-env` pods request 1.8 CPU units and 5.5 Gi of memory. The manager and dashboard containers set only limits, and Kubernetes uses the limit as the request. To deploy Wazuh on Kubernetes locally, the cluster should have at least the following resources available:

- 2 CPU units
- 6 Gi of memory
- 10 Gi of storage

#### Pods in Pending state

If a Wazuh pod stays `Pending` and `kubectl describe pod <pod> -n wazuh` shows `Insufficient cpu` or `Insufficient memory` in its events, the nodes do not have enough free resources for its requests. Add nodes or use bigger ones. To see what each node has requested, run `kubectl describe nodes` and check the `Allocated resources` section.

### Persistent volume sizes

| Claim | EKS | Local |
|---|---|---|
| Indexer, one per node | 50 Gi | 5 Gi |
| Manager master | 20 Gi | 5 Gi |
| Manager worker, one per node | 20 Gi | 5 Gi |
| Dashboard | 1 Gi | 1 Gi |

With no agents, the indexer uses about 650 MB per node for the threat intelligence content, and the manager master about 2.7 GB, 2.3 GB of them for the vulnerability feed. The indexer volume is the one that grows: its size depends on the number of agents and on the retention of the findings indices (90 days). The local hostpath provisioners do not enforce the claim size, so the local deployment takes its space from the node disk. To change the sizes, see [Performance](../performance.md#storage-volume-sizing).
