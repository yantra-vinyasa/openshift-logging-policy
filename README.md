# OpenShift Logging Policies

This directory contains the configuration to generate multiple RHACM Policies that deploy the OpenShift Logging operator and configure it to forward logs to Splunk.

The policies are grouped into a PolicySet named `openshift-logging`.
The PolicySet is bound to an existing Placement named `hub-only`.

The policies are split into:
1. `openshift-logging-namespace`
2. `openshift-logging-operator` (depends on namespace)
3. `openshift-logging-instance` (depends on operator)

## Structure

- **operator/**: Contains the OperatorGroup and Subscription resources to install the operator.
- **resources/**: Contains the Namespace definition, ServiceAccount, and ClusterRoleBinding for the log collector.
- **instance/**: Contains the `ClusterLogging` instance and `ClusterLogForwarder` (CLF) configuration to forward logs to Splunk.
- **policyGenerator.yaml**: The configuration for the PolicyGenerator.
- **kustomization.yaml**: Kustomize file to trigger the generator.

## Usage

Ensure you have the Kustomize plugin for PolicyGenerator installed.

```bash
kustomize build --enable-alpha-plugins .
```

## Prerequisites

- **Splunk Secret**: The `ClusterLogForwarder` configuration assumes a secret named `splunk-secret` exists in the `openshift-logging` namespace containing the HEC token in the key `hecToken`. You may need to add this secret to the policy or ensure it exists on the target cluster.
