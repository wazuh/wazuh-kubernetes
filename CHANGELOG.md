## [v5.0.1]

### Added

| Issue | Comment |
| - | - |

### Changed

| Issue | Comment |
| - | - |

### Removed

| Issue | Comment |
| - | - |

### Fixed

| Issue | Comment |
| - | - |
| [#1339](https://github.com/wazuh/wazuh-installation-assistant/issues/1339) | `tools/repository_bumper.sh` bumps a version that follows an underscore, such as the one of `wazuh-agent_X.Y.Z_amd64.deb`, and leaves a longer number alone, such as `5.0.10` in a `5.0.1` bump |
| [#1824](https://github.com/wazuh/wazuh-kubernetes/issues/1824) | Allow TCP 443 egress from the Wazuh indexer pods with the `indexer-egress-external` NetworkPolicy, so the indexer can download the CTI content when NetworkPolicies are enforced, raise the Wazuh indexer CPU limit from 1 to 2 cores in the `envs/eks` and `envs/local-env` overlays for the initial CTI content load, and fix the `manager-egress-external` description |
| [#1344](https://github.com/wazuh/wazuh-installation-assistant/issues/1344) | `tools/repository_bumper.sh` updates `CHANGELOG.md` in the archived format: it renames the first section to the new version, keeps the entries not published yet, adds the old version to `Prior versions`, and fails when it cannot do it |

## Prior versions

- [v5.0.0](https://github.com/wazuh/wazuh-kubernetes/blob/v5.0.0/CHANGELOG.md)
