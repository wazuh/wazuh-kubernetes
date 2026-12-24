## [v5.0.4]

### Added

| Issue | Comment |
| - | - |

### Changed

| Issue | Comment |
| - | - |
| [#1611](https://github.com/wazuh/wazuh-kubernetes/pull/1611) | Remove unused deployability/deps install in k8s integration tests |

### Removed

| Issue | Comment |
| - | - |

### Fixed

| Issue | Comment |
| - | - |
| [#1339](https://github.com/wazuh/wazuh-installation-assistant/issues/1339) | `tools/repository_bumper.sh` bumps a version that follows an underscore, such as the one of `wazuh-agent_X.Y.Z_amd64.deb`, and leaves a longer number alone, such as `5.0.10` in a `5.0.4` bump |
| [#1613](https://github.com/wazuh/wazuh-kubernetes/pull/1613) | Report skipped bumps in the repository bumper workflow |
| [#1595](https://github.com/wazuh/wazuh-kubernetes/pull/1595) | Fix changelog check to accept Prior versions entries |
| [#1563](https://github.com/wazuh/wazuh-kubernetes/pull/1563) | Fix bumper workflow failure when bump produces no changes |
| [#1526](https://github.com/wazuh/wazuh-kubernetes/issues/1526) | Bumper script issue when the tag is set to false |
| [#1467](https://github.com/wazuh/wazuh-kubernetes/issues/1467) | Errors on bumper execution |
| [#1449](https://github.com/wazuh/wazuh-kubernetes/issues/1449) | Change API password to default |
| [#1340](https://github.com/wazuh/wazuh-kubernetes/issues/1340) | Fix test for deployment |
| [#1824](https://github.com/wazuh/wazuh-kubernetes/issues/1824) | Allow TCP 443 egress from the Wazuh indexer pods with the `indexer-egress-external` NetworkPolicy, so the indexer can download the CTI content when NetworkPolicies are enforced, raise the Wazuh indexer CPU limit from 1 to 2 cores in the `envs/eks` and `envs/local-env` overlays for the initial CTI content load, and fix the `manager-egress-external` description |
| [#1344](https://github.com/wazuh/wazuh-installation-assistant/issues/1344) | `tools/repository_bumper.sh` updates `CHANGELOG.md` in the archived format: it renames the first section to the new version, keeps the entries not published yet, adds the old version to `Prior versions`, and fails when it cannot do it |

## Prior versions

- [v5.0.1](https://github.com/wazuh/wazuh-kubernetes/blob/v5.0.1/CHANGELOG.md)
- [v5.0.0](https://github.com/wazuh/wazuh-kubernetes/blob/v5.0.0/CHANGELOG.md)
