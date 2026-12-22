This article describes the Microsoft.AzLocal.CSSTools **2612 release train**, including its build and revision updates, supported to run on Azure Local deployments. The latest revision is [1.2612.22.1](https://www.powershellgallery.com/packages/Microsoft.AzLocal.CSSTools/1.2612.22.1).

# Download the update

Run `Update-Module` on each Azure Local cluster node. After the update is installed, remove any version already loaded in the current runspace and import the updated module.

```powershell
Update-Module -Name Microsoft.AzLocal.CSSTools
Remove-Module -Name Microsoft.AzLocal.CSSTools
Import-Module -Name Microsoft.AzLocal.CSSTools
```

# Navigation

| Reference | Summary |
| --- | --- |
| [Functions](functions/README.md) | Public commands, parameters, and examples. |
| [Insights](insights/README.md) | Diagnostic components, analyzers, and rules. |
| [Remediations](remediations/README.md) | Signed remediation scripts, prerequisites, and expected impact. |
| [Scripts](scripts/README.md) | Signed scripts for support scenarios led by Microsoft CSS or Engineering. |

# What's new

**Performance highlights**

- **Batched Hyper-V inventory.** VM discovery uses at most two CIM queries, and DVD inventory adds three bulk CIM queries for the selected VMs instead of querying each VM's drives separately. Network adapter inventory also uses bulk reads and matches results to VMs in memory. See [Core Framework](#core-framework).
- **Fewer default connectivity probes.** The DiagnosticSettings connectivity Insight no longer runs supplemental direct TCP probes by default. Standard connectivity checks still run; direct TCP testing is opt-in.
- **Fewer remote calls for Arc diagnostics.** Selected AKS Arc service and MOC checks run on the node being evaluated rather than querying peers.

## Core Framework

CSSTools now queries the local Hyper-V CIM provider (`root\virtualization\v2`) directly for VM and device inventory. The VM, DVD drive, and network adapter commands retrieve inventory in batches rather than making repeated per-VM Hyper-V cmdlet calls. The hard disk command reuses the current CIM configuration returned by `Get-AzsSupportVM` to look up storage attachments without rediscovering the VM. These read-only commands return reporting objects that CSSTools uses in its mounted ISO, virtual switch, and ghost CSV checks.

- [Get-AzsSupportVM](functions/Get-AzsSupportVM.md): Retrieves local VMs, including powered-off VMs, and returns their current CIM configuration for reuse by other inventory commands. Supports exact name or ID lookups.
- [Get-AzsSupportVMDvdDrive](functions/Get-AzsSupportVMDvdDrive.md): Collects DVD drives and mounted ISO paths in bulk, including empty drives. Uses targeted Hyper-V cmdlet calls only where SCSI controller numbering is needed.
- [Get-AzsSupportVMHardDiskDrive](functions/Get-AzsSupportVMHardDiskDrive.md): Reads current storage allocations associated with a VM's CIM configuration and returns file-backed disk paths.
- [Get-AzsSupportVMNetworkAdapter](functions/Get-AzsSupportVMNetworkAdapter.md): Collects adapter, port, and virtual switch data in bulk, including disconnected guest adapters, for selected VMs or the local host.
- [Get-AzsSupportArbClusterResource](functions/Get-AzsSupportArbClusterResource.md): Uses Failover Clustering inventory, rather than the Hyper-V CIM provider, to identify the Arc Resource Bridge virtual machine cluster resource.

## Detailed Changes

### Upgrade Considerations

Review these behavior changes before you update scripts or compare results with 1.2609.30.2.

- **Result shape:** [Invoke-AzsSupportInsight](functions/Invoke-AzsSupportInsight.md) now returns the same result shape for local and multi-node runs. `Results` contains a flat list of component results, and `Nodes` contains per-node metadata and collection status. Scripts that previously read local node metadata directly from the result should now read `Nodes[0]`. On a local run, `ComputerName` is now an array. Use `Nodes[0].ComputerName` for the string.
- **OS configuration scope:** without `-ComputerName`, the OS configuration checks now cover only the current node and do not compare nodes. To compare nodes, run `Invoke-AzsSupportInsight -ComputerName (Get-ClusterNode).Name` in a local session on a cluster node. This copies CSSTools to nodes that have an older version or none.
- **Arc Gateway clusters:** the connectivity check no longer turns on Arc Gateway mode automatically from the Arc agent's gateway URL. It now also tests the endpoints the gateway serves, using the node's proxy settings (normally the Arc proxy). Investigate any `FAILURE` on these endpoints. The check no longer tests the gateway URL itself. To run the gateway test, use `Test-AzureLocalConnectivity -AzureRegion <region> -ArcGatewayURL <url>`.
- **New `FAILURE` results:** Node Connection Status now includes the Arc agent's own connectivity check and reports `FAILURE` for any endpoint that the agent cannot reach. In 1.2609.30.2 it was never worse than `WARNING`. It also reports at least `WARNING` when the agent has a gateway URL.
- **Cluster-wide connectivity tests:** before you run `Test-AzureLocalConnectivity -Scope Cluster`, run `Install-Module AzStackHci.DiagnosticSettings -RequiredVersion 0.7.4 -Scope AllUsers` on every node. Otherwise the test stops with a module version drift or module not installed error. The CSSTools analyzers do not need this per-node install.

### Insight Framework & Remediation

- Local Insight runs show analyzer progress within each component without requiring `-Verbose`. Verbose output highlights execution and export boundaries; per-file details move to Debug.
- Preview checks are hidden in the HTML report, including from summaries, counts and navigation, without changing their execution, status aggregation, logging or raw results.
- Insight telemetry now records every rule outcome (`SUCCESS`, `INFO`, `WARNING`, `FAILURE`, `UNKNOWN` and `NOT_APPLICABLE`), rather than only actionable results. Existing logging controls still apply.
- Local and remote command execution reports which node each command is starting on.

### New Insights Added

- Added the Azure Local 2611 [Known Issues](insights/KnownIssues.md) analyzer and a read-only check for a Microsoft Defender Attack Surface Reduction policy that can block solution updates on versions 2605 through 2611.
- Added a [Known Issues](insights/KnownIssues.md) check for ReFS MSPi exposure on Azure Local 2607 through 2609 and for the applicable Known Issue Rollback configuration on 2610.
- Added a [Lifecycle Orchestration](insights/LifecycleOrchestration.md) check that compares the installed Azure Local solution release with the Microsoft-published update manifest. It warns when the release is nearing the support boundary and reports `FAILURE` for a release older than N-6. It reports `NOT_APPLICABLE` when it cannot download the manifest.
- Added a [Host Network](insights/HostNetwork.md) check that reports a `FAILURE`, with remediation guidance, when a host managed by Network ATC has no Hyper-V virtual switch.
- Added a [Control Plane Operations](insights/ControlPlaneOperations.md) check for the MOC cloud agent service. It flags the service when its registry entry has `DeleteFlag` set.
- Added two [OS configuration](insights/OperatingSystem.md) health sections through DiagnosticSettings:
  - **Third-Party Endpoint Security** lists recognized third-party endpoint security products. It reports `WARNING` on every node with a recognized product, including expected products.
  - **CSV Filter Compatibility** reports file-system filter problems that the cluster identified for Cluster Shared Volumes.

### DiagnosticSettings Reporting

Updated AzStackHci.DiagnosticSettings to 0.7.4 and expanded what the HTML report explains.

- **Connectivity:** the report distinguishes UDP time (NTP) probes from HTTP and TCP checks and shows NTP retry outcomes. Regions where a connectivity test is not supported are handled without error. Private Link endpoint detections are reported with corrected guidance.
- **OS configuration and security:** policy intent is shown separately from observed settings, including indexed policy evidence and saved-policy coverage. The report also shows security capability observations, baseline comparisons with plain-language guidance on which differences need review, file-system filter provenance, and Drift Control diagnostics.
- **Assessment scope:** cluster findings are separated from per-node grades, and mixed captures are graded from each node's own outcome. The report introduction explains component and node status, and incomplete assessments state which evidence was unavailable.
- **Hardware:** Storage Spaces Direct disk counts are compared by media type when inventories are complete. Partial disk evidence is retained when some nodes fail, and optional investigation guidance is offered for disks with an unspecified media type.
- **Power plan:** Hyper-V power plan guidance is tailored to the assessed host and workload.

### Networking

- [Host Network](insights/HostNetwork.md) treats Network ATC's `Validating` state as non-error. Intent-dependent adapter checks report `NOT_APPLICABLE` when Network ATC or network intents are absent, while adapter inventory remains available.
- On hosts without Hyper-V virtual switches, the virtual switch analyzer no longer fails with parameter-binding errors. It reports the missing switch through the new presence check and skips switch-dependent checks.
- The Azure region DNS check now takes its endpoints from AzStackHci.DiagnosticSettings instead of bundled regional tables, and skips wildcard and placeholder entries. It reports `WARNING` for a name without an address record. It reports `NOT_APPLICABLE` in PowerShell 7 and for a region that the endpoint list does not cover, and `UNKNOWN` when it cannot read the list.

### AKS Arc / MOC / ARB

- Updated Support.AksArc to 1.3.164. Selected AKS Arc checks now evaluate local services and MOC configuration on the node being checked, avoiding false findings caused by peer-node access failures for those checks. Remote nodes now report AKS Arc results instead of `NOT_APPLICABLE`.
- These existing [AKS Arc and MOC tests](insights/ControlPlaneOperations.md) now run as local rules: the MOC PowerShell configuration registry pointer and its target path, the Node Agent FQDN argument on multi-node clusters, and the `DeleteFlag` checks for the node agent and host agent services. The failover cluster service test (FC-0011) and the single cloud agent instance test (MOC-0006) no longer run; cluster analyzers cover cluster health, and a local service count cannot confirm cluster-wide uniqueness.
- Added the `AzStack.Arc` module, which provides Arc Resource Bridge discovery, including `Get-AzsSupportArbClusterResource`.
- [Azure Resource Bridge checks](insights/ControlPlaneOperations.md#mocarb) now distinguish the appliance management address from the Kubernetes API virtual IP. They use the appropriate target for each check and probe TCP reachability separately from ICMP. The API port check reports `FAILURE` when either probe fails, including when only ping is blocked.
- Azure Resource Bridge remediation guidance targets only the selected bridge VM, its cluster resource and its appliance identity. When no unique endpoint or appliance can be determined, the guidance explains how to identify one rather than offering a command that could act on the wrong resource.

### Infrastructure & Modules

- CSSTools loads Support.AksArc and AzStackHci.DiagnosticSettings from its own bundle rather than copying them into the system PowerShell module directory. Existing copies are not removed.
- Hyper-V virtual machine inventory checks, including the mounted ISO check, now use the new CIM-based functions and require the `CimCmdlets` module rather than the Hyper-V PowerShell module. For VMs with a SCSI DVD drive, the mounted ISO check still needs the Hyper-V module.
- Removed the previously deprecated `Set-AzsSupportPhysicalDiskIndicator` command. Use the native Storage cmdlets for physical disk indicator operations.

### Bug Fixes & Misc

- A failed or unusable Azure CLI extension inventory now reports `UNKNOWN` without recommending extension removal. Confirmed unmanaged extensions still produce a warning.
- Ghost CSV checks now show where enumeration was incomplete using redacted paths. Incomplete enumeration or VM disk inventory does not authorize cleanup.
- Native verbose messages no longer use a conflicting dependency alias, while still respecting the caller's verbosity settings.
- Links in collected reports are escaped correctly on Windows PowerShell when paths contain apostrophes.

---

# Contact Us

For questions or assistance, see [questions or feedback](https://learn.microsoft.com/en-us/azure/azure-local/manage/support-tools#questions-or-feedback).
