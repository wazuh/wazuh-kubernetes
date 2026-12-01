# Configuration Files

## Storage configuration

Persistent volumes are provisioned through the `wazuh-volumes` `StorageClass`

- **Base definition**: The base StorageClass is defined in `wazuh/base/storage-class.yaml`, without a provisioner. Apply it through an overlay
- **EKS overlay**: `envs/eks/storage-class.yaml` configures `wazuh-volumes` to use the EBS CSI driver with encrypted `gp3` volumes, a `Retain` reclaim policy and volume expansion enabled
- **Local overlay**: `envs/local-env/storage-class.yaml` configures `wazuh-volumes` for local provisioners such as `microk8s.io/hostpath` or `k8s.io/minikube-hostpath`

The `provisioner`, `parameters` and `reclaimPolicy` of an existing StorageClass cannot be changed: `kubectl apply` rejects the update. To change them, delete the StorageClass and apply the overlay again. The volumes already provisioned keep working.

Before deployment:

- Verify that the `provisioner` value matches a valid storage provisioner in your cluster (`kubectl get sc`), and in case of local deployment verify the contents of `envs/local-env/storage-class.yaml`

## Resource requests and replicas

CPU, memory, and storage settings are controlled via Kustomize patches under `envs/`

- **Indexer resources**:
  - EKS: `envs/eks/indexer-resources.yaml` adjusts `resources` and persistent volume size for the `wazuh-indexer` StatefulSet
  - Local: `envs/local-env/indexer-resources.yaml` reduces replicas and keeps modest resource requests for local development

- **Manager resources**:
  - EKS: `envs/eks/wazuh-master-resources.yaml` and `envs/eks/wazuh-worker-resources.yaml` configure CPU, memory, and persistent volume size for the Wazuh manager master and worker StatefulSets
  - Local: `envs/local-env/wazuh-resources.yaml` reduces the Wazuh manager workers to one replica. It and `envs/local-env/wazuh-master-resources.yaml` also narrow `WAZUH_INDEXER_HOSTS` of the worker and master StatefulSets to the single indexer, `wazuh-indexer-0.wazuh-indexer:9200`

## Indexer setup configuration

The Wazuh indexer reads an optional file, `setup.yml`, to change the default settings of its index templates and to switch to custom ISM retention policies. The keys are defined by the Setup module of the Wazuh indexer, not by this repository: see [Setup plugin customization](https://github.com/wazuh/wazuh-indexer-plugins/blob/5.0.0/docs/ref/modules/setup/customization.md).

Nothing changes unless you enable it: without the file, the indexer applies its packaged defaults.

- **Where it lives**: `/usr/share/wazuh-indexer/config/wazuh-indexer-setup/setup.yml` in the indexer container. The image ships a copy with every key commented out, plus an editable copy of each default ISM policy and a README. The file you provide replaces `setup.yml` as a whole, and the other files stay as the image ships them. Images that predate the feature do not have this directory, so the file has no effect on them.
- **How to provide it**: edit `wazuh/indexer_stack/wazuh-indexer/setup/setup.yml`, which holds a minimal example (three shards for the events data streams). Then uncomment the `components:` lines at the end of `envs/eks/kustomization.yml` or `envs/local-env/kustomization.yml` and run `kubectl apply -k` as usual. A ConfigMap generated from that file, `indexer-setup`, is mounted on every indexer pod, so all of them get the same file.
- **File mode**: the ConfigMap is mounted with `defaultMode: 0444`. The indexer StatefulSet has no `fsGroup`, so a file readable only by its owner or its group would not be readable by the indexer. The file holds no secrets.
- **When it applies**: the indexer reads the file when it initializes the cluster, and a ConfigMap mounted with `subPath` is not updated in a running pod. After changing the file, run `kubectl apply -k` and restart the indexer pods with `kubectl -n wazuh rollout restart statefulset/wazuh-indexer`. The settings apply only to the indices created afterwards: the existing indices keep theirs. Every pod that can be elected cluster manager needs the same file; the ConfigMap is mounted on all of them, so restart them all with the command above.
- **Custom ISM policies**: set `policies.<policy-id>.custom: true` in `setup.yml` and provide a file named `<policy-id>.json`, with that same policy id, in the same directory. Add the file to the ConfigMap generator in `wazuh/indexer_stack/wazuh-indexer/setup/kustomization.yml` and mount it as the commented example in `indexer-setup-patch.yaml` shows. The image already carries an editable copy of each default policy in that directory (for example `stream-events-policy.json`); to start from it, copy it from a running pod with `kubectl -n wazuh exec wazuh-indexer-0 -c wazuh-indexer -- cat /usr/share/wazuh-indexer/config/wazuh-indexer-setup/stream-events-policy.json`. The rules that the policy file must follow are in the plugin documentation linked above.
- **Invalid files**: an unknown key or a wrong value does not stop the indexer and the pods stay `Ready`, but the setup stops before it creates the index templates: its status becomes `failed`, the events template does not exist, and the indexer log names the key and the file. Check the result as described below.

To check the result, the setup status must be `ready` and the events template must show the configured value (replace `<password>` with the Indexer admin password):

```bash
kubectl -n wazuh exec wazuh-indexer-0 -c wazuh-indexer -- curl -sk -u admin:<password> 'https://127.0.0.1:9200/.wazuh-setup-status/_doc/setup-status?filter_path=_source'
kubectl -n wazuh exec wazuh-indexer-0 -c wazuh-indexer -- curl -sk -u admin:<password> 'https://127.0.0.1:9200/_index_template/wazuh-events-v5-security-template?filter_path=**.number_of_shards'
kubectl -n wazuh logs wazuh-indexer-0 -c wazuh-indexer | grep -E 'Setup configuration file|Index template setting override|Setup initialization failed'
```

The log lines `Setup configuration file` and `Index template setting override` confirm that the file was read, and `Setup initialization failed` names the key that was rejected.

## Ingress and external access

External access to the Wazuh dashboard is provided through a Traefik `IngressRouteTCP` with TLS passthrough

- The dashboard route is defined in `wazuh/base/ingressRoute-tcp-dashboard.yaml`
- The `HostSNI(...)` match must be updated with the fully qualified domain name (FQDN) you will use to access the dashboard

Typical values:

- **EKS**: DNS name of the load balancer created by the Traefik Service
- **Local environment**: leave the file empty and reach the dashboard with `kubectl port-forward`

## Network policies

Network policies restrict communication between pods to enforce security boundaries

- **Base policies**: Located in `wazuh/base/`
  - `default-deny-all.yaml`: Denies all ingress and egress traffic not explicitly allowed by other policies
  - `Allow-DNS-np.yaml`: Permits DNS resolution traffic to `kube-dns` in the `kube-system` namespace

- **EKS-specific policies**: Located in `envs/eks/network-policies/`
  - `allow-ingress-to-dashboard.yaml`: Allows ingress controller traffic to the Wazuh dashboard
  - `allow-ingress-to-manager-master.yaml`: Allows ingress controller traffic to the Wazuh manager master
  - `allow-ingress-to-manager-worker.yaml`: Allows ingress controller traffic to the Wazuh manager workers

## Credentials and secrets

The passwords of the Wazuh indexer and Wazuh API accounts are generated for each deployment by `tools/utils/deployment/credentials-conf.sh`, and reach the pods through the `indexer-credentials-<hash>`, `manager-credentials-<hash>` and `dashboard-credentials-<hash>` Secrets that `wazuh/kustomization.yml` generates from `wazuh/config/credentials/*.env`. See [Credentials](../credentials.md).

The same script generates the shared key for manager cluster membership, on port `1516`, into `wazuh/config/credentials/cluster.key`, which reaches the managers through the `wazuh-cluster-key-<hash>` Secret. It is not an account inside an image and `password-tool.sh` does not cover it: the managers read it from the Secret on every container start. See [The cluster key and the agent enrollment password](../credentials.md#the-cluster-key-and-the-agent-enrollment-password), which also covers changing it on a deployment that is already running.

The agent enrollment password is not in the manifests: the master generates a random one in `/etc/wazuh-manager/authd.pass` on its first start, and distributes it to the workers.

> **Important**: each component stores its passwords on its first start. Editing `config/credentials/*.env`, or the generated Secrets, afterwards does not change the accounts: [Credentials](../credentials.md#rotating-a-password-on-a-running-deployment) has the procedure.

## Persistence configuration

When customizing your Wazuh Kubernetes deployment, certain files and directories must be persisted to retain your changes across pod restarts and recreations. This is critical for maintaining custom configurations, user credentials, and security settings.

### PersistentVolumeClaims and ConfigMaps

Kubernetes uses PersistentVolumeClaims (PVCs) and ConfigMaps to persist data outside of pod lifecycles:

- **PersistentVolumeClaims**: Used for stateful data like logs, queues, and Indexer data. When a pod is deleted and recreated, data in PVCs remains intact.
- **ConfigMaps**: Used for configuration files. ConfigMaps can be mounted as files in pods and updated independently of the pod lifecycle.

The Wazuh deployment already uses PVCs for every directory that has to outlive a pod:

| Workload | Path | What it holds |
| --- | --- | --- |
| Manager master and worker | `/etc/wazuh-manager` | Configuration, `client.keys`, the agent enrollment password `authd.pass`, certificates |
| Manager master and worker | `/var/wazuh-manager/api/configuration` | Wazuh API configuration and its user database, `rbac.db`, on the master only |
| Manager master and worker | `/var/wazuh-manager/logs` | Manager logs |
| Manager master and worker | `/var/wazuh-manager/queue` | Agent state, queues, the manager databases, and the manager keystore (`queue/keystore`) with the `wazuh-manager` indexer password |
| Manager master and worker | `/var/wazuh-manager/var/multigroups` | Generated multigroup shared configuration |
| Manager master and worker | `/var/wazuh-manager/data` | Detection content: ruleset, IoC databases, GeoIP and time zone data |
| Indexer | `/var/lib/wazuh-indexer` | Indices, the security index (the accounts) and the `.initialized` marker |
| Dashboard | `/usr/share/wazuh-dashboard/config` | `opensearch_dashboards.yml` and the keystore |

Two of these need seeding, because a PVC starts empty where the equivalent Docker named volume
would have been filled from the image. An init container copies the content out of the image the
first time the claim is used:

- `/var/wazuh-manager/data` is not part of the manager image's permanent-data snapshot, so nothing
  would restore it at runtime. The image does refresh the subtrees it owns (`data/tzdb`,
  `data/store/schema`, `data/store/enrichment`) on every start, so upgrades still pick up new
  content.
- `/usr/share/wazuh-dashboard/config` holds `opensearch_dashboards.keystore`, which the dashboard
  entrypoint creates only when it is absent and which carries
  `wazuh_ai_assistant.encryptionKey`. Without the claim every dashboard pod would generate a new
  key and anything encrypted with the previous one would become unreadable. The claim also keeps
  `opensearch_dashboards.yml`, which the entrypoint rewrites from the environment on every start:
  the settings this deployment sets are therefore always current, but a setting a newer image
  ships and no environment variable covers stays at the value the claim was seeded with. Deleting
  the claim picks those up: the dashboard then takes its passwords again from `dashboard.env`, which
  must therefore hold the current values, and generates a new `wazuh_ai_assistant.encryptionKey`.

For additional configuration files, use ConfigMaps as described above.

> **Important**: When creating ConfigMaps for configuration files, ensure the file content is properly formatted and validated before applying. Malformed configuration files can prevent pods from starting.

For more information on Kubernetes storage concepts, refer to the official Kubernetes documentation:

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
