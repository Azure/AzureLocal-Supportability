# ControlPlaneOperations

This script checks the state of the Azure Local Control Plane services, such as Microsoft Onprem Cloud, Azure Resource Bridge, Arc Services, etc.

## AzStackHci.DiagnosticSettings.NetworkConnectivity

Uses the AzStackHci.DiagnosticSettings module and Test-AzureLocalConnectivity function to test connectivity 
    to required endpoints for Azure Local. Data is also collected from the Arc for Servers Agent on each node.
    The results of the connectivity tests are then evaluated in the
    associated rules, which set the status of the analyzer accordingly.

| Rule | Synopsis |
| --- | --- |
| AzStackHci.DiagnosticSettings.NetworkConnectivity | Rule to evaluate the results of network connectivity tests performed by the AzStackHci.DiagnosticSettings.NetworkConnectivity analyzer. |
| AzStackHci.DiagnosticSettings.SslInspection | Rule to flag TLS / SSL inspection (HTTPS interception) in front of Azure Local endpoints. |
| AzStackHci.DiagnosticSettings.PrivateLinkConfiguration | Rule to evaluate Azure Local Private Link configuration health from the connectivity test results. |
| AzStackHci.DiagnosticSettings.CrlRevocationOffline | Rule to flag certificate revocation (CRL / OCSP) checks that could not be completed because the CA's revocation responder is unreachable from an Azure Local node. |
| AzStackHci.DiagnosticSettings.AzureConnectionStatus | Reports this Azure Local node's Azure connection state: its cloud registration status (Get-AzureStackHCI), its Arc for Servers agent status (azcmagent), and whether the Arc machine has an Azure Private Link Scope. |

## Support.AksArc

Checks AKS Arc health, evaluating selected node service checks locally without querying peers.

| Rule | Synopsis |
| --- | --- |
| Support.AksArc.MocPsConfiguration | Validate the local MOC PowerShell registry pointer and its target path. |
| Support.AksArc.NodeAgentFqdn | Validate the local Node Agent FQDN argument on multi-node clusters. |
| Windows.System.Service.State | This script checks the state of a service on the system. |
| Windows.System.Service.PendingDeletion | Check the local service registry for a pending-deletion flag. |
| Windows.System.WMI.Timeout | Check for WMI timeout on a specific namespace and class. |
| Support.AksArc.KnownIssue | Parses the results of the Support AKS Arc Known Issue test and determines if a known issue exists based on the test results. |

### Support.AksArc Tests

Tests are sourced from `Get-SupportAksArcKnownIssues` in **Support.AksArc version 1.3.164**. Descriptions are the upstream wording. A test evaluated by a local rule checks only the node running the analyzer; peer nodes are not queried. A test evaluated by `Support.AksArc.KnownIssue` runs the upstream test function and reports its result.

The deployment size comes from `Get-AzsSupportStampInformation` (`NumberOfNodes`), which reflects the intended deployment recorded by the solution rather than live cluster state. When it reports a single node, the tests that only compare peers (MOC-0005 and MOC-0021) are reported as `NOT_APPLICABLE` with no finding. The remaining tests still run, including MOC-0003 and MOC-0018, because a single node is still a one-node failover cluster and the cloud agent is still a clustered role. If the node count cannot be read, no test is skipped.

| Test ID | Description | Evaluated By |
| --- | --- | --- |
| FC-0011 | Checks if the Failover Cluster service is responsive and running on all nodes. | Skipped. Cluster health is evaluated by the cluster analyzers. |
| MOC-0001 | Checks if the current MOC version is the latest patch version. | `Support.AksArc.KnownIssue` |
| MOC-0003 | Validates that the MOC Cloud Agent service is running on all nodes. | `Support.AksArc.KnownIssue` |
| MOC-0004 | Checks if any MOC nodes are not in the 'Active' state. | `Support.AksArc.KnownIssue` |
| MOC-0005 | Validates that all MOC nodes are in sync with the cluster nodes. | `Support.AksArc.KnownIssue`. `NOT_APPLICABLE` on a single-node deployment. |
| MOC-0006 | Validates that there is only one instance of the MOC Cloud Agent running. | Skipped. A local service count cannot validate cluster-wide uniqueness. |
| MOC-0007 | Validates that the MOC Powershell is not stuck in an updating state. | `Support.AksArc.KnownIssue` |
| MOC-0008 | Validates that the Windows Event Log service is running on all nodes. | Local rule: `Windows.System.Service.State` (`EventLog`) |
| MOC-0009 | Validates that no gallery images are stuck in deleting state. | `Support.AksArc.KnownIssue` |
| MOC-0010 | Checks if the MOC admin token has expired or is about to expire. | `Support.AksArc.KnownIssue` |
| MOC-0011 | Validates that all MOC nodes have the Node Agent installed and running. | Local rules: `Windows.System.Service.State`, then `Windows.System.Service.PendingDeletion` (`wssdagent`) |
| MOC-0012 | Checks for any missing Cloud agent issues in the MOC environment. | Local rules: `Windows.System.Service.State`, then `Windows.System.Service.PendingDeletion` (`wssdcloudagent`) |
| MOC-0013 | Checks if any MOC certificates are expired. | `Support.AksArc.KnownIssue` |
| MOC-0014 | Validates that all MOC nodes have the MocHostAgent installed and running. | Local rules: `Windows.System.Service.State`, then `Windows.System.Service.PendingDeletion` (`mochostagent`) |
| MOC-0015 | Checks if the MOC Identity Tokens are empty. | `Support.AksArc.KnownIssue` |
| MOC-0016 | Checks if the MOC PS Configuration is corrupted. | `Support.AksArc.KnownIssue` |
| MOC-0017 | Validates if the Virtual Machine is stuck in a delete_failed state. | `Support.AksArc.KnownIssue` |
| MOC-0018 | Checks if the Cloud Agent is configured with a ClusterAffinityRule. | `Support.AksArc.KnownIssue` |
| MOC-0019 | Checks if the registry path for the MOC PS Config is missing. | Local rule: `Support.AksArc.MocPsConfiguration` |
| MOC-0020 | At least one user storage container is configured to proceed with AKS Arc cluster creation. | `Support.AksArc.KnownIssue` |
| MOC-0021 | Checks that the `wssdagent` service ImagePath contains the canonical FQDN `<node>.<clusterDomain>` for `--nodeagentfqdn` (multi-node only). A mismatch causes `x509: certificate is valid for ..., not <FQDN>`. | Local rule: `Support.AksArc.NodeAgentFqdn`. `NOT_APPLICABLE` on a single-node deployment. |
| MOC-0023 | Validates if the Virtual Machine is stuck in a pending state. | `Support.AksArc.KnownIssue` |
| VMMS-0012 | Checks if the Virtual Machine Management service is responsive and running on all nodes. | Local rules: `Windows.System.Service.State` (`vmms`), then `Windows.System.WMI.Timeout` (`root\virtualization\v2`, `Msvm_ComputerSystem`) |

## MocArb

This script validates network connectivity and configuration for MOC and ARB.

| Rule | Synopsis |
| --- | --- |
| MocArb.MocHostAgentService | Validate that the MOC Host Agent service (mochostagent) is running on this node. |
| MocArb.MocHostAgentLogStale | Detect a hung MOC Host Agent (mochostagent) service by checking for stale logs. |
| MocArb.MocStoragePathAccessible | Validate MOC working directory on ClusterStorage is accessible. |
| MocArb.MocFqdnResolution | Validate MOC FQDN can be resolved via DNS from this node. |
| MocArb.MocTcpPort | Validate MOC Cloud Agent FQDN is listening on TCP port 55000 from this node. |
| MocArb.MocIpAccessibility | Validate MOC FQDN is accessible from all network interfaces on this node. |
| MocArb.MocLogFileRecent | Validate MOC Host Agent log file is recent. |
| MocArb.ArbVmRunningState | Validate ARB control-plane VM is in a Running state in Hyper-V. |
| MocArb.ArbVmNoCheckpoints | Validate ARB control-plane VM has no Hyper-V checkpoints (snapshots). |
| MocArb.ArbClusterResourceOnline | Validate ARB VM cluster resource is Online. |
| MocArb.ArbVSwitchIntent | Validate ARB VM virtual network adapter is on a management or converged intent vSwitch. |
| MocArb.ArbVMVlanId | Check the ARB VM network configuration for VLAN drift |
| MocArb.ArbTcpPort | Validate ICMP and TCP port 6443 connectivity to the ARB Kubernetes API endpoint from this node. |
| MocArb.ArbIpAccessibility | Validate the ARB VM management IP is accessible from network interfaces on this node. |
| MocArb.ArbKubernetesApiHealth | Validate the ARB Kubernetes API floating endpoint is healthy. |
| MocArb.ArbPodHealth | Validate ARB Kubernetes system component health. |
| MocArb.ArbApplianceStatus | Validate that the Arc Resource Bridge appliance is online in Azure. |

## SdnDiagnostics.NC.FailoverCluster

Checks the health of the SDN Failover Cluster Network Controller components using SdnDiagnostics PSModule

| Rule | Synopsis |
| --- | --- |
| SdnDiagnostics.HealthTest | Parses the results of the SDN diagnostics health test and converts them into an insight rule object. |

### SdnDiagnostics Health Tests

Tests are sourced from `Debug-SdnNetworkController` in **SdnDiagnostics version 4.2609.24.2019**, scoped to the FailoverCluster Network Controller (FCNC) cluster type.

| Test Function | Description |
| --- | --- |
| Test-SdnNonSelfSignedCertificateInTrustedRootStore | Validate the Cert in Host's Root CA Store to detect if any Non Root Cert exist. |
| Test-SdnEncryptionCertificateIsPresent | Validates that the encryption certificate is present on the network controller node. |
| Test-SdnDiagnosticsCleanupTaskEnabled | Ensures the scheduled task (FcDiagnostics) responsible for etl compression is enabled and running. |
