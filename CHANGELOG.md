## [v5.0.0]

### Added

| Issue | Comment |
| - | - |
| [#1780](https://github.com/wazuh/wazuh-kubernetes/issues/1780) | Add an optional kustomize component that provides the Indexer setup configuration file, `setup.yml`, to every Indexer pod through a ConfigMap, with a minimal example and a commented line to enable it in the `envs/eks` and `envs/local-env` overlays |
| [#1681](https://github.com/wazuh/wazuh-kubernetes/issues/1681) | Add a worked agent enrollment example to the EKS and local deployment guides, and pass `--agent-san localhost` in the certificate command of the local guide. |
| [#1647](https://github.com/wazuh/wazuh-kubernetes/issues/1647) | Add the agent listener (`remoted`) certificate to the `manager-certs` secret and to both manager statefulsets. |
| [#1638](https://github.com/wazuh/wazuh-kubernetes/issues/1638) | Document how to change the default Wazuh indexer and Wazuh API passwords, the manager cluster key and the agent enrollment password, and add a check for default credentials. |
| [#1578](https://github.com/wazuh/wazuh-kubernetes/issues/1578) | Readiness and liveness probes on Wazuh deployment. |
| [#1506](https://github.com/wazuh/wazuh-kubernetes/issues/1506) | Added bump-issue-link support for Revert Stage Bump. |
| [#1534](https://github.com/wazuh/wazuh-kubernetes/pull/1534) | Add integration test module docs |
| [#1310](https://github.com/wazuh/wazuh-kubernetes/issues/1310) | Implement the wazuh-kubernetes integration testing module |
| [#1460](https://github.com/wazuh/wazuh-kubernetes/pull/1460) | Review and Implement AWS Tagging Policy in wazuh-kubernetes |
| [#1392](https://github.com/wazuh/wazuh-kubernetes/issues/1392) | Support Revert bump functionality in wazuh-kubernetes |
| [#1365](https://github.com/wazuh/wazuh-kubernetes/issues/1365) | Add `--set-as-main` flag support to repository bumper — `wazuh-kubernetes` |
| [#1338](https://github.com/wazuh/wazuh-kubernetes/issues/1338) | Wazuh Manager/agent Separation - Kubernetes - Breaking changes summary |
| [#1319](https://github.com/wazuh/wazuh-kubernetes/issues/1319) | Missing documentation in the wazuh-kubernetes repository |
| [#1309](https://github.com/wazuh/wazuh-kubernetes/pull/1309) | Add version and revision on wazuh-certs-tool.sh and config.yml files. |
| [#957](https://github.com/wazuh/wazuh-kubernetes/issues/957) | Development - Kubernetes - Analize Network Policies |
| [#1262](https://github.com/wazuh/wazuh-kubernetes/issues/1262) | Missing branch/tag checkout step in Kubernetes deployment documentation |
| [#954](https://github.com/wazuh/wazuh-kubernetes/issues/954) | Development - Kubernetes - Adapt the PR tests |

### Changed

| Issue | Comment |
| - | - |
| [#1803](https://github.com/wazuh/wazuh-kubernetes/issues/1803) | Read `internal_users.yml` in the default credentials check from the `wazuh-indexer-security` configuration directory of the Wazuh indexer image, falling back to `opensearch-security` |
| [#1801](https://github.com/wazuh/wazuh-kubernetes/issues/1801) | Raise the Wazuh indexer JVM heap to 2 GB (`-Xms2g -Xmx2g`) and set the indexer pod memory to 2Gi requests and 4Gi limits in the EKS and local-env overlays. |
| [#1796](https://github.com/wazuh/wazuh-kubernetes/issues/1796) | Rename the StorageClass to `wazuh-volumes`, switch the EKS class to the EBS CSI driver with `gp3` volumes and volume expansion, and resize the claims to 50Gi for the indexer and 20Gi for the managers on EKS and 5Gi in the base manifests. Document the expansion procedure and the StorageClass handling during the migration from 4.x. |
| [#1779](https://github.com/wazuh/wazuh-kubernetes/issues/1779) | Move the migration from 4.x out of `upgrade.md` to its own page, `migration.md`, so the upgrade page covers only upgrades between 5.x releases |
| [#1774](https://github.com/wazuh/wazuh-kubernetes/pull/1774) | Describe the 5.0.0 product in the docs without the pre-release chronology, remove the RC 1 cluster key migration from `credentials-conf.sh` and `check-default-credentials.sh`, fix the agent backup link and pin the links to other Wazuh repositories to `v5.0.0` |
| [#1773](https://github.com/wazuh/wazuh-kubernetes/issues/1773) | Stop deploying the manager's indexer client certificate: remove `manager.pem` and `manager-key.pem` from the `manager-certs` secret and the `indexer-connector` files from both manager StatefulSets, and update the docs |
| [#1762](https://github.com/wazuh/wazuh-kubernetes/issues/1762) | Add runnable steps for the migration from 4.x in `upgrade.md`: deploy 5.0 in another namespace or in `wazuh` once 4.x is removed, export the agent identity from the 4.x master claim, copy it into the 5.0 manager without `tar`, keep the agents out until the import, copy the 4.x alerts with reindex from remote, and map the 4.x settings to 5.0 |
| [#1736](https://github.com/wazuh/wazuh-kubernetes/issues/1736) | Align the docs with the 5.0.0 code and packages: certificates tool URLs, Traefik output, root CA location, worker credentials, `remoted` bind address, agents from other namespaces, master warning, 4.x migration path; ignore `wazuh/wazuh-ca` |
| [#1725](https://github.com/wazuh/wazuh-kubernetes/issues/1725) | Adapt the manifests to the RC 2 per-package credentials: manager configuration in `/etc/wazuh-manager`, per-connection CA files, trust material copied as root-owned regular files, no `fsGroup` or `SYS_CHROOT`, and passwords generated without `wazuh-credentials.sh` |
| [#1703](https://github.com/wazuh/wazuh-kubernetes/issues/1703) | Rename the `wazuh-wui` Server API user to `wazuh-internal-client` in the credentials check and the documentation. The `WAZUH_MANAGER_WUI_PASSWORD` key keeps its name. |
| [#1714](https://github.com/wazuh/wazuh-kubernetes/issues/1714) | Add the Server API certificate (`apid`) issued by `wazuh-certs-tool.sh` to the `manager-certs` secret and the master statefulset, and add `--api-san` to `certificates-conf.sh`. |
| [#1710](https://github.com/wazuh/wazuh-kubernetes/pull/1710) | Hardening traefik deployment |
| [#1708](https://github.com/wazuh/wazuh-kubernetes/pull/1708) | Delete secrets and add random creation for authd.pass and cluster_key |
| [#1705](https://github.com/wazuh/wazuh-kubernetes/pull/1705) | Start the Kubernetes integration tests from PR labels |
| [#1660](https://github.com/wazuh/wazuh-kubernetes/issues/1660) | Adapt Kubernetes manifests to install-time credential generation |
| [#1673](https://github.com/wazuh/wazuh-kubernetes/issues/1673) | Adapt the deployment to the HTTPS communication changes |
| [#1636](https://github.com/wazuh/wazuh-kubernetes/issues/1636) | Agent enrollment fails on EKS because Traefik never expose port 1517 |
| [#1610](https://github.com/wazuh/wazuh-kubernetes/issues/1610) | Adapt certificate deployment to unified manager certificate layout |
| [#1608](https://github.com/wazuh/wazuh-kubernetes/pull/1608) | Change Codebuild runners to Github runners. |
| [#1567](https://github.com/wazuh/wazuh-kubernetes/issues/1567) | Update deployment for Wazuh Indexer 5.0.0 RBAC. |
| [#1569](https://github.com/wazuh/wazuh-kubernetes/pull/1569) | Add new WF for changelog check |
| [#1522](https://github.com/wazuh/wazuh-kubernetes/pull/1522) | Migrate the gha runner to codebuild |
| [#1504](https://github.com/wazuh/wazuh-kubernetes/pull/1504) | PR Revamp modifications 5.x |
| [#1459](https://github.com/wazuh/wazuh-kubernetes/pull/1459) | Forbid run local deployment test in draft PRs |
| [#1432](https://github.com/wazuh/wazuh-kubernetes/issues/1432) | Unification of user UID and GID |
| [#1370](https://github.com/wazuh/wazuh-kubernetes/issues/1370) | Kubernetes - Ensure correct Wazuh manager certificates ownership |
| [#1363](https://github.com/wazuh/wazuh-kubernetes/pull/1363) | Update artifact URLs file extension from .yml to .yaml |
| [#1358](https://github.com/wazuh/wazuh-kubernetes/pull/1358) | Updated wazuh-kubernetes documentation config and tooling versions to meet new standards. |
| [#1341](https://github.com/wazuh/wazuh-kubernetes/issues/1341) | Errors in the startup of Wazuh manager |
| [#1326](https://github.com/wazuh/wazuh-kubernetes/issues/1326) | Development - Separate Agent/Manager - Kubernetes - Adapt deployment |
| [#1305](https://github.com/wazuh/wazuh-kubernetes/issues/1305) | Update Wazuh Kubernetes local deployment documentation |
| [#1295](https://github.com/wazuh/wazuh-kubernetes/issues/1295) | Replace the Nginx ingress controller with an alternative that has long-term support. |
| [#958](https://github.com/wazuh/wazuh-kubernetes/issues/958) | Development - Kubernetes - Update documentation |
| [#949](https://github.com/wazuh/wazuh-kubernetes/issues/949) | Development - Kubernetes - Modify the networking of the Wazuh deployment |
| [#948](https://github.com/wazuh/wazuh-kubernetes/issues/948) | Development - Kubernetes - Modify deployment configuration in Kubernetes |
| [#1137](https://github.com/wazuh/wazuh-kubernetes/issues/1137) | Remove Wazuh Manager deprecated daemons and CLI tools |
| [#1107](https://github.com/wazuh/wazuh-kubernetes/issues/1107) | DevOps - Kubernetes - OpenSearch 3.0 deprecated settings |

### Removed

| Issue | Comment |
| - | - |

### Fixed

| Issue | Comment |
| - | - |
| [#1824](https://github.com/wazuh/wazuh-kubernetes/issues/1824) | Allow TCP 443 egress from the Wazuh indexer pods with the `indexer-egress-external` NetworkPolicy, so the indexer can download the CTI content when NetworkPolicies are enforced, raise the Wazuh indexer CPU limit from 1 to 2 cores in the `envs/eks` and `envs/local-env` overlays for the initial CTI content load, and fix the `manager-egress-external` description |
| [#8133](https://github.com/wazuh/internal-devel-requests/issues/8133) | Fix the minimum cluster resources in the docs: 8 CPU units and 16 Gi of memory with example node sizes on EKS, and 3 CPU units and 6 Gi of memory locally |
| [#1763](https://github.com/wazuh/wazuh-kubernetes/issues/1763) | Fix docs drift: explain that the EKS `wazuh-storage` StorageClass uses the in-tree `kubernetes.io/aws-ebs` name served by the EBS CSI driver, mark `DISCOVERY_SERVICE` and `KUBERNETES_NAMESPACE` as not required, and stop listing the Wazuh API under the `wazuh-master` domain |
| [#1734](https://github.com/wazuh/wazuh-kubernetes/issues/1734) | Write the rotated `wazuh-manager` password into the manager keystores from a one-off pod with the managers scaled to zero, instead of into the running managers |
| [#1707](https://github.com/wazuh/wazuh-kubernetes/issues/1707) | Stop certificates-conf.sh when wazuh-certs-tool.sh fails and give config.yml back to the invoking user |
| [#1687](https://github.com/wazuh/wazuh-kubernetes/issues/1687) | Make the Wazuh dashboard readiness probe fail on a non-2xx response, and point the three dashboard probes to `/app/login`, so the pod is not reported Ready while the dashboard answers `503`. |
| [#1685](https://github.com/wazuh/wazuh-kubernetes/issues/1685) | Add `localhost` (local) and the load balancer FQDN (EKS) to the dashboard certificate SAN in the sample `config.yml`, document how to verify it, and that a domain of your own also goes in the dashboard `HostSNI` rule. |
| [#1606](https://github.com/wazuh/wazuh-kubernetes/issues/1606) | Report skipped bumps in the repository bumper workflow |
| [#1595](https://github.com/wazuh/wazuh-kubernetes/pull/1595) | Fix changelog check to accept Prior versions entries |
| [#1559](https://github.com/wazuh/wazuh-kubernetes/issues/1559) | Fix bumper workflow failure when bump produces no changes |
| [#1526](https://github.com/wazuh/wazuh-kubernetes/issues/1526) | Bumper script issue when the tag is set to false |
| [#1467](https://github.com/wazuh/wazuh-kubernetes/issues/1467) | Errors on bumper execution |
| [#1449](https://github.com/wazuh/wazuh-kubernetes/pull/1449) | Change API password to default |
| [#1340](https://github.com/wazuh/wazuh-kubernetes/issues/1340) | Fix test for deployment |

## Prior version

- []()