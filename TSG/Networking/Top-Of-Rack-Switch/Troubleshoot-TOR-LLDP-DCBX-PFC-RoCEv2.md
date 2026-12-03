<!-- tsg-metadata
{
    "schema": "azure-local-supportability/tsg-metadata/v2",
    "document_type": "troubleshoot",
    "products": ["Azure Local"],
    "detector": {
        "type": "command",
        "signal": "Get-NetAdapterQos and Cisco NX-OS show interface priority-flow-control"
    }
}
-->

# Troubleshoot LLDP, DCBX, and PFC for RoCEv2 Storage on Cisco NX-OS

| Field | Value |
|---|---|
| **Component** | Networking / Top-of-Rack Switch / RDMA (RoCEv2) |
| **Severity** | High |
| **Applicable Scenarios** | Azure Local clusters using RoCEv2 storage on Cisco NX-OS top-of-rack switches. The firmware remediation (Resolution Step 3) applies only to Mellanox ConnectX NICs. |
| **Affected Versions** | Azure Local 23H2 and later |
| **Audience** | Azure Local operators and network engineers |
| **Document Version** | 1.0 (2026-06-10) |

> [!IMPORTANT]
> **Impact:** PFC can remain operationally off on the storage priority, causing RoCEv2 storage latency, stalls, RDMA health faults, and workload disruption. Diagnosis is read-only. Remediation changes switch and NIC firmware state and must follow the maintenance and storage-health gates in [Resolution](#resolution).

This guide addresses one validated failure case: competing Windows and Mellanox firmware LLDP agents, followed by Cisco NX-OS PFC auto-negotiation that does not converge in the remediated single-agent state. It diagnoses that state and establishes three outcomes: a durable Windows LLDP agent, forced PFC on Cisco storage ports, and a disabled Mellanox firmware LLDP/DCBX agent. The first two outcomes apply to any RoCEv2 cluster on Cisco NX-OS, including clusters with non-Mellanox NICs such as Intel E810. The third outcome applies only to Mellanox ConnectX NICs.

The companion documents own the baseline design and protocol details:

- [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) defines the end-to-end RDMA QoS requirements and Cisco NX-OS configuration.
- [Explicit Congestion Notification](./Reference-TOR-Explicit-Congestion-Notification.md) explains ECT/CE marking and endpoint congestion feedback. ECN is not the failure investigated here.

> **Version naming used in this guide.** Each Azure Local release has an OS
> baseline (for example, 23H2 or 24H2) and a solution (build) version written as
> `MAJOR.YYMM`. The major number tracks the OS baseline: `11.xxxx` builds (for
> example, 11.2507) are 23H2-based, and `12.xxxx` builds (for example, 12.2607)
> are 24H2-based. The platform fix referenced in this guide ships in solution
> version 12.2607, which is 24H2-based. Where a behavior or fix is tied to a
> specific build, this guide cites the solution version; where guidance applies
> regardless of build, it names the OS baseline. To read your own versions, run
> `Get-AzureStackHCI` (or check the Azure portal) and compare the reported OS and
> solution versions to those cited here.

> **Plan a maintenance window.** Remediation touches NIC
> firmware and resets or reboots storage NICs node by node. Schedule **at least a
> 4-hour maintenance window for a 4-node cluster**, and budget longer for larger
> clusters or for clusters whose storage plane has no card-level redundancy
> (single card per plane), where each node must be drained and rebooted in
> sequence. The Diagnosis steps are read-only and safe during production hours;
> the Resolution steps are not.

> **Start here (fast path).** If you just need to get moving, follow these five moves; each links to the section with the full detail.
> 1. **Match the scope and symptom.** RoCEv2 storage on Cisco NX-OS, with storage PFC failing to remain operational? If yes, continue. On Aruba CX, an LLDP `multiple_peers` error on storage ports is the same dual-agent conflict; see [Affected Configurations](#affected-configurations). Otherwise, use the [QoS design reference](./Reference-TOR-QOS-Policy-Configuration.md) and platform-specific support guidance.
> 2. **Confirm it (read-only, safe in production).** Work the [Diagnosis Steps](#diagnosis-steps) to confirm the dual LLDP-agent conflict. If PFC is already correct, stop here.
> 3. **Fix it (in a maintenance window).** Apply [Resolution](#resolution) Step 1 (make the Windows LLDP agent durable), Step 2 (force PFC at the switch), and, on Mellanox nodes only, Step 3 (disable the Mellanox firmware LLDP agent).
> 4. **Pick your Step 3 activation method.** Your topology (REDUNDANT vs NOT-REDUNDANT) and NIC generation decide which of Options 1 to 4 is safe; use the option table in Resolution Step 3.
> 5. **Verify.** Run [Verification After Remediation](#verification-after-remediation) on both the host and the switch.

## Contents

1. [Relationship to Official Documentation](#relationship-to-official-documentation)
2. [Recommended Configuration (RoCEv2 Deployments)](#recommended-configuration-rocev2-deployments)
3. [Problem](#problem)
4. [Symptoms](#symptoms)
5. [Affected Configurations](#affected-configurations)
6. [Contributing Factors](#contributing-factors)
7. [Running the PowerShell in this guide](#running-the-powershell-in-this-guide)
8. [Mapping NIC Roles to Switch Ports](#mapping-nic-roles-to-switch-ports)
9. [Diagnosis Steps](#diagnosis-steps)
10. [Resolution](#resolution)
11. [Verification After Remediation](#verification-after-remediation)
12. [Prevention](#prevention)
13. [Known Limitations and Open Items](#known-limitations-and-open-items)
14. [References](#references)
15. [Appendix A: Test Evidence Matrix](#appendix-a-test-evidence-matrix)
16. [Appendix B: Cisco NX-OS Command Reference](#appendix-b-cisco-nx-os-command-reference)
17. [Appendix C: Acronym Quick Reference](#appendix-c-acronym-quick-reference)

## Relationship to Official Documentation

This guide supplements, but does not redefine, the official Azure Local network requirements. The [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) is the repository authority for the standards-based design and Cisco NX-OS realization.

This TSG adds only the validated incident path: detect competing LLDP agents, verify that Cisco PFC auto mode is not operational, force PFC locally, disable the Mellanox firmware agent, and verify the resulting state. Forced PFC removes activation dependency on DCBX negotiation; it does not remove the switch's ability to advertise DCBX TLVs.

For the official network requirements and background on RDMA, DCBX, and related concepts, see:
- [Host network requirements for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements)
- [Physical network requirements for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/plan/physical-network-requirements)

## Recommended Configuration (RoCEv2 Deployments)

The required end state for this failure case is:

1. The Windows LLDP agent is durably enabled on the Network ATC fabric adapters.
2. Cisco NX-OS forces PFC on priority 3 for every storage-facing port; PFC activation does not depend on DCBX auto-negotiation.
3. The Mellanox firmware LLDP/DCBX agent is disabled, leaving one host LLDP identity per link.

The local host `Willing = False` posture is retained, but it is not the cause of this failure and does not imply that the Windows LLDP agent transmits DCBX TLVs. See [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) for the full baseline configuration.

## Problem

Azure Local clusters using Mellanox ConnectX NICs with RoCEv2 storage can expose two LLDP identities on each link: one from the Windows LLDP agent and one from NIC firmware. The dual-agent state is the combined result of Windows LLDP enablement and the firmware agent's default state; it is not an intentional Network ATC configuration.

After the firmware agent is disabled, direction-split capture confirms that the Windows agent sends bare LLDP without DCBX TLVs at the host NDIS layer. On Cisco NX-OS 10.3(4a), PFC auto mode did not converge in this state, while forced PFC remained operational. The switch reported `Detected: CIN`, but the reason for that internal reading is not established. This guide acts on the proven operational contrast and does not assert an unverified Cisco mechanism. See [Appendix A](#appendix-a-test-evidence-matrix).

When PFC is inactive, RDMA storage traffic, specifically Server Message
Block (SMB) Direct over RoCEv2, loses its lossless guarantee. Under load,
this can
cause storage timeouts, RDMA.Alert health faults, and in severe cases,
Cluster Shared Volume (CSV) access failures and VM disruption.

## Symptoms

Operators may observe one or more of the following:

- `Microsoft.Health.FaultType.StorageSubsystem.RDMA.Alert` health faults
  oscillating across cluster nodes
- `Get-NetAdapterQos` shows `OperationalFlowControl` missing priority 3
  or `RemoteFlowControl: Not Available`
- Switch-side `show interface priority-flow-control` shows `PFC Oper Off`
  on storage ports configured with PFC auto
- Switch-side `show lldp dcbx` shows `Detected: CIN` (instead of IEEE) on
  storage ports in PFC auto mode, while a port on the same host configured for
  forced PFC (`mode on`) shows `IEEE 802.1` (observed on Cisco NX-OS 10.3(4a)).
  The switch does not report an IEEE 802.1 DCBX peer on that port in PFC auto
  mode; the precise reason for the `CIN` reading is not
  established (see Contributing Factors and Known Limitations).
- Switch-side `show lldp neighbors` shows two different chassis-IDs per
  storage port (MAC-based from NIC firmware and hostname-based from Windows)
- On Cisco NX-OS: PFC auto mode fails to converge despite PFC being
  configured on both host and switch
- On Aruba CX: `DCBx operational state: multiple_peers` and
  `PFC operational state: inactive` on cluster storage ports. This was observed
  on AOS-CX 10.16.1030. Earlier versions (for example, 10.13.1150) may silently
  pick one LLDP peer and converge, which hides the dual-agent issue until an
  upgrade exposes it. See the Aruba CX row in
  [Affected Configurations](#affected-configurations).
- Periodic storage latency spikes or SMB Direct connection drops during
  normal operation

## Affected Configurations

| Component | In scope | Stop condition |
| --- | --- | --- |
| NIC | Any RoCEv2 NIC for Resolution Steps 1 and 2. Mellanox ConnectX-4 Lx through ConnectX-7 for Step 3; activation behavior varies by generation. | Without a Mellanox ConnectX adapter, skip Step 3 (the WinMFT remediation). Still apply Steps 1 and 2, and use the switch-side neighbor count in [Verification](#verification-after-remediation) to check for a competing non-Mellanox firmware agent. |
| RDMA transport | RoCEv2 storage | Stop if storage uses iWARP; this PFC failure path does not apply. |
| Switch: Cisco NX-OS | Auto-PFC behavior validated on 10.3(4a) | None. This is the validated platform. |
| Switch: Aruba CX (AOS-CX) | Dual-agent `multiple_peers` deadlock (see [Symptoms](#symptoms)). Inferred from a production deployment; not reproduced in the in-house Cisco test matrix. | Do not reuse Cisco commands. Remove the second LLDP agent with Resolution Step 3 (Mellanox), and force PFC with `flow-control priority rxtx 3` on each storage interface per the AOS-CX documentation. This Aruba syntax is not validated in this guide's lab; confirm it on your AOS-CX release before use. |
| Switch: other operating systems | Potentially affected (untested) | Use the platform's supported diagnostics and configuration guidance. Do not reuse Cisco commands. |

## Contributing Factors

Three observed conditions control this failure and its remediation.

### Factor 1: Dual LLDP Agent (Host Side)

On Mellanox-based clusters, two LLDP agents are typically active on each
storage port at the same time. Azure Local's pre-deployment Environment
Validator enables the Windows agent on the physical adapters (to validate the
switch DCBX and PFC advertisements before deployment); the NIC firmware agent
is enabled by the firmware's own default and is not disabled during
deployment:

| Agent | Identity | TTL | DCBX TLVs | Source |
|---|---|---|---|---|
| Windows `mslldp.sys` | Hostname (e.g., `NODE01`) | ~120s | None (bare LLDP, CONFIRMED on host egress) | OS networking stack |
| Mellanox NIC firmware | NIC MAC address | ~30s | IEEE 802.1 DCBX (clean) | NIC firmware |

The two agents advertise different identities on one physical link. Diagnosis must establish which agents are active before firmware state is changed.

Switches react differently to the two identities. Cisco NX-OS sees one identity at a time. Aruba CX sees both at once and enters `DCBx operational state: multiple_peers`, where it refuses to negotiate DCBX with either agent and PFC goes inactive. The Aruba behavior is inferred from a production deployment; it was not reproduced in the in-house Cisco test matrix.

### Factor 2: Cisco Auto-Negotiation Detects CIN, Not IEEE

With the firmware agent disabled, Cisco NX-OS 10.3(4a) in PFC auto mode reported `Detected: CIN` and PFC did not converge. A forced-PFC port on the same host remained operational. The precise reason for the `CIN` display is not established, so this guide relies only on the observed PFC contrast. Detailed packet and switch evidence is in [Appendix A](#appendix-a-test-evidence-matrix).

### Factor 3: Switch PFC Mode (Switch Side)

Most Azure Local switch configurations use `priority-flow-control mode on`
(locally forced PFC), which is not affected by DCBX negotiation issues.
However, some deployments use `priority-flow-control auto` or rely on DCBX
to negotiate PFC. In these configurations, Factors 1 and 2 prevent PFC
from converging.

## Running the PowerShell in this guide

The PowerShell blocks in this guide are meant to be copied and pasted, in full,
into an **elevated** Windows PowerShell session on a cluster node (open it from an
RDP session to the node, or from the node's local console). Right-click PowerShell
and choose "Run as administrator"; the storage, cluster, and firmware cmdlets used
here require it.

Most of the larger blocks run cluster-wide from a single node: they call
`Get-ClusterNode` and `Invoke-Command` to fan out to every node, so you only need
to paste them on one node, not on each node in turn. Where a command must be run
locally on a specific node (for example the firmware reset in Resolution Step 3), the step
says so explicitly. The switch-side commands are different: those are entered on
the top-of-rack switch CLI, not in PowerShell, and each such block is labeled with
the switch vendor it applies to.

> When you paste a multi-line block, paste the whole block at once. The PowerShell
> prompt will show continuation markers (`>>`) for the inner lines; that is normal.
> Press Enter once after the final line if the prompt does not return on its own.

> **Tip: capture the output to a file for Microsoft Support.** The discovery
> commands in this guide are read-only, so it is safe to record an entire session
> to a transcript file. If you may need to share results with Microsoft Customer
> Support, start a transcript before you begin and stop it when you are done:
>
> ```powershell
> Start-Transcript -Path "C:\Temp\LLDP-DCBX-PFC_$($env:COMPUTERNAME)_$(Get-Date -Format yyyyMMdd-HHmmss).txt"
> # ... run the discovery steps in this guide ...
> Stop-Transcript
> ```
>
> The transcript captures every command and its output in one text file you can
> attach to a support case. Note that it records everything typed in the session,
> so review the file before sharing.

## Mapping NIC Roles to Switch Ports

> **Prerequisite, do this first.** Complete this mapping before the Diagnosis and
> Resolution steps. Diagnosis Steps 4 through 6 and every Resolution step reference
> the per-port storage and mgmt/compute map you build here. If you jump straight
> into the diagnosis scripts you will stall at the first "Which ports?" callout.

Before you run any switch-side command that targets specific ports (the
diagnosis steps below, the forced PFC policy in the Resolution section, and the
switch-side verification), you must know which physical switch port on each
top-of-rack (ToR) switch connects to which **role** of host NIC. The PFC policy
is asymmetric (forced PFC on storage ports, explicitly off on management and
compute ports), so applying it to the wrong port is a real risk. This section shows how
to build, on each node, a list of storage NIC MAC addresses and a separate list
of management/compute NIC MAC addresses, then correlate those MACs to specific
switch ports so the correct ports can be identified, labeled, and configured.

Work through this once per cluster. The host MAC addresses are stable, so the
mapping is durable until you re-cable or replace a NIC.

### First, determine your network topology

Azure Local clusters use one of two network topologies, defined by how NetworkATC
intents assign physical NICs to traffic types. The correct PFC policy depends on
which one you have, so determine this before mapping or configuring any port.

| Topology | What it means | How NICs carry traffic | Storage-port PFC | Mgmt/compute-port PFC |
|----------|---------------|------------------------|------------------|-----------------------|
| **Disaggregated** | Storage runs on its own dedicated NICs, separate from management/compute | Distinct physical NICs per role; storage NICs carry only RDMA storage traffic | **Forced ON** (priority 3) | **Explicitly OFF** |
| **Fully converged** | One intent; the same physical NICs carry storage, compute, and management | Every physical NIC trunks storage, compute, and management on different priorities | **Forced ON** (priority 3) | N/A: there are no separate mgmt/compute ports; every port is also a storage port and stays Forced ON |

To determine which you have, list the NetworkATC intents:

```powershell
Get-NetIntent | Select-Object IntentName, IntentType
```

- **Disaggregated:** you will see a **dedicated storage intent** (its `IntentType`
  prints as `Storage`) separate from the management/compute intent (whose
  `IntentType` prints as a number such as `10`, because it combines management and
  compute). Storage runs on its own NICs. This is the asymmetric case, and the
  rest of this section and the forced-ON/explicit-OFF policy in Step 2 apply
  directly.
- **Fully converged:** you will see a **single intent** whose `IntentType` combines
  storage with management and compute (no separate `Storage` intent). Every
  physical NIC is a storage port. There is no asymmetry to configure: force PFC ON
  on all of those host ports and do not set any of them OFF.

The remainder of this section is written for the disaggregated topology (the
common Azure Local deployment model and the one in scope for this guide). If your
cluster is fully converged, classify every physical NIC as a storage port and
force PFC ON on all of them.

### Step A: Classify host NIC ports by role and collect MACs

The authoritative source for which adapters are storage versus
management/compute is the NetworkATC intent that assigned them. Do not infer the
role from "RDMA enabled": in a converged or partly converged design, the
management and compute uplinks are often RDMA-capable Mellanox ports too, and
they also report RDMA enabled, so classifying on RDMA alone mislabels them as
storage.

Instead, read the storage adapter list directly from the `Storage`-type intent.
NetworkATC exposes that list in the intent's `NetAdapterNamesAsList` field (the
singular `NetAdapterName` is blank on most builds). Any physical adapter named in
the storage intent is a storage port; every other physical adapter is a
management/compute port. Run the following **once** from any node in the cluster;
it loops over every node with `Get-ClusterNode` so you do not have to collect
MACs node by node:

```powershell
# Collect and classify the physical NICs on EVERY cluster node in one pass.
# The NetworkATC intents are the authoritative source: an adapter is Storage if
# it is in the Storage intent, Mgmt/Compute if it is in the management/compute
# intent, and "Other" if it is in no intent at all (for example a Dell onboard
# LOM or BMC-shared port that NetworkATC does not manage).
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$rows = Invoke-Command -ComputerName $nodes -ScriptBlock {
    # Adapter names for each plane come straight from the intents. They live in
    # NetAdapterNamesAsList (NetAdapterName is blank on most builds). Normalize to
    # an array whether the field is a real array or a single comma-joined string.
    $storageIntent   = Get-NetIntent | Where-Object { $_.IntentType -match 'Storage' }
    $storageAdapters = @($storageIntent.NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    $mgmtIntent      = Get-NetIntent | Where-Object { $_.IntentType -notmatch 'Storage' }
    $mgmtAdapters    = @($mgmtIntent.NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }

    foreach ($nic in Get-NetAdapter -Physical -ErrorAction SilentlyContinue) {
        # No dedicated Storage intent => the cluster is fully converged; every
        # physical NIC carries storage (see the converged note after this step).
        # If the mgmt/compute intent list is unreadable on this build, fall back to
        # treating any non-storage adapter as Mgmt/Compute so real uplinks are never
        # hidden. Adapters in NO intent are tagged "Other" so onboard/BMC LOMs do
        # not get mislabeled as mgmt/compute uplinks.
        $role = if (-not $storageAdapters)                   { 'Storage (converged)' } elseif ($storageAdapters -contains $nic.Name)  { 'Storage' } elseif (-not $mgmtAdapters)                    { 'Mgmt/Compute' } elseif ($mgmtAdapters -contains $nic.Name)     { 'Mgmt/Compute' } else                                           { 'Other (not in ATC intent)' }
        # Card identity: two ports sharing the same Segment:Bus:Device are the two
        # ports of one dual-port card. Formatted in hex so it matches the
        # seg:bus:dev shown by `mst status -v` (for example 0000:8b:00). Slot is the
        # physical PCI slot, a human-friendly "which card" label (may read blank or
        # 'Onboard' on some platforms; CardNo below is the reliable indicator).
        $hw   = Get-NetAdapterHardwareInfo -Name $nic.Name -ErrorAction SilentlyContinue
        $card = if ($hw) { '{0:x4}:{1:x2}:{2:x2}' -f $hw.Segment, $hw.Bus, $hw.Device } else { '' }
        $slot = if ($hw -and $null -ne $hw.Slot -and $hw.Slot) { "Slot $($hw.Slot)" } elseif ($hw) { 'Onboard' } else { '' }
        [pscustomobject]@{
            Node    = $env:COMPUTERNAME
            NIC     = $nic.Name                  # interface alias, e.g. 'ethernet 3'
            Adapter = $nic.InterfaceDescription  # model, e.g. 'Mellanox ConnectX-6 Dx Adapter'
            MAC     = $nic.MacAddress            # format: 00-00-5E-00-53-A1
            Status  = $nic.Status
            Role    = $role
            Card    = $card                      # PCI Segment:Bus:Device (same value = same card)
            Slot    = $slot                      # physical PCI slot label
        }
    }
} | Select-Object Node, NIC, Adapter, MAC, Status, Role, Card, Slot

# Assign a friendly per-node card number (Card 1, Card 2, ...) so two ports on the
# same physical card visibly share a label. This is what makes "same card" obvious.
foreach ($g in ($rows | Group-Object Node)) {
    $i = 0; $map = @{}
    foreach ($c in ($g.Group | Where-Object { $_.Card } |
            Select-Object -ExpandProperty Card | Sort-Object -Unique)) {
        $i++; $map[$c] = "Card $i"
    }
    foreach ($r in $g.Group) {
        $label = if ($r.Card -and $map.ContainsKey($r.Card)) { $map[$r.Card] } else { 'n/a' }
        $r | Add-Member -NotePropertyName CardNo -NotePropertyValue $label -Force
    }
}

# Full table, sorted so each node's ports are grouped by role and physical card.
# (Includes Disconnected ports so you can see the complete inventory.) Ports that
# share a CardNo (or Slot) are on the same physical card.
$rows | Sort-Object Node, Role, Card, NIC |
    Format-Table Node, NIC, MAC, Status, Role, CardNo, Slot, Adapter, Card -AutoSize

# The MAC lists you will carry to the switch. Only 'Up' ports are listed,
# because a Disconnected port has no live link and therefore no entry in the
# switch MAC address table to map (revisit those ports if they later come Up).
# CardNo and Slot show, at a glance, whether the two ports of a plane are on the
# same card (NOT-REDUNDANT) or on different cards (REDUNDANT).
"STORAGE MACs (Up):"
$rows | Where-Object { $_.Role -like 'Storage*' -and $_.Status -eq 'Up' } |
    Sort-Object Node, NIC | Select-Object Node, NIC, Adapter, MAC, CardNo, Slot | Format-Table -AutoSize
"MGMT/COMPUTE MACs (Up):"
$rows | Where-Object { $_.Role -eq 'Mgmt/Compute' -and $_.Status -eq 'Up' } |
    Sort-Object Node, NIC | Select-Object Node, NIC, Adapter, MAC, CardNo, Slot | Format-Table -AutoSize
# Adapters in no ATC intent (for example onboard/BMC LOMs, or the iDRAC RNDIS
# virtual NIC, which shows as 'Remote NDIS Compatible Device' with no Card/Slot).
# These are NOT storage and NOT ATC-managed mgmt/compute uplinks; do not put them
# on the storage switch PFC lists. Listed only so you can account for every port.
"OTHER (not in ATC intent) (Up):"
$rows | Where-Object { $_.Role -like 'Other*' -and $_.Status -eq 'Up' } |
    Sort-Object Node, NIC | Select-Object Node, NIC, Adapter, MAC, CardNo, Slot | Format-Table -AutoSize

# ===== CARD-LEVEL REDUNDANCY VERDICT (printed last so it is the final thing you
# see). One row per node. 'Storage cards' / 'Mgmt cards' = how many distinct
# physical cards that plane's ports are spread across. 2+ on BOTH planes =>
# REDUNDANT (a whole-card mlxfwreset leaves a surviving port in every plane, so
# the firmware reset is safe live). Anything less => NOT-REDUNDANT (a plane sits on one card,
# so resetting it drops the whole plane; drain the node before the firmware reset). This is
# about CARD-level redundancy only; port/cable/switch redundancy, which a
# two-port-per-plane design has either way, is unaffected.
$verdict = foreach ($g in ($rows | Group-Object Node)) {
    $sCards = @($g.Group | Where-Object { $_.Role -like 'Storage*'  -and $_.Card } |
        Select-Object -ExpandProperty Card | Sort-Object -Unique)
    $mCards = @($g.Group | Where-Object { $_.Role -eq 'Mgmt/Compute' -and $_.Card } |
        Select-Object -ExpandProperty Card | Sort-Object -Unique)
    # The card-level redundancy verdict (REDUNDANT/NOT-REDUNDANT) is useful on any
    # vendor, so we always show it. The reset ACTION (Step 3 Option 1/2/3) is
    # Mellanox-only, so on a node with no Mellanox NICs we still report the verdict
    # but mark the action n/a and point to the switch-side neighbor check.
    $hasMlx = @($g.Group | Where-Object { $_.Adapter -match 'Mellanox|ConnectX|NVIDIA' }).Count -gt 0
    $isRedundant = ($sCards.Count -ge 2 -and $mCards.Count -ge 2)
    [pscustomobject]@{
        Node            = $g.Name
        'Storage cards' = $sCards.Count
        'Mgmt cards'    = $mCards.Count
        Verdict         = if ($isRedundant) { 'REDUNDANT' } else { 'NOT-REDUNDANT' }
        'Reset action'  = if (-not $hasMlx)     { 'n/a; Step 3 reset/reboot is Mellanox-only (use switch-side neighbor check)' } elseif ($isRedundant) { 'Live reset OK (no drain)' } else                  { 'DRAIN node first (Option 2 or 3)' }
    }
}
""
"==================== CARD-LEVEL REDUNDANCY VERDICT (firmware reset) ===================="
$verdict | Sort-Object Node | Format-Table -AutoSize
"'Storage cards' / 'Mgmt cards' = how many physical cards back the storage plane"
"and the management/compute plane on that node. NOT-REDUNDANT means at least one"
"of those planes has both its ports on a single card; resetting that card drops"
"the whole plane, so drain the node first. Port/cable/switch redundancy is"
"unaffected. If Reset action is n/a, the node has no Mellanox NICs: skip Step 3 on"
"that node, but still apply Steps 1 and 2."
"=============================================================================="
```

If `Invoke-Command` remoting is not available, run the inner `foreach` block
directly on each node (it works unchanged, using the local adapters).

This script prints a clean **CARD-LEVEL REDUNDANCY VERDICT** table at the very
bottom of its output, one row per node, with `Storage cards` / `Mgmt cards` counts,
a `Verdict` (REDUNDANT or NOT-REDUNDANT), and the matching `Reset action`. Above
that, every table includes a `CardNo` column (Card 1, Card 2, ...) and a `Slot`
column: the two ports of a single dual-port card share the same `CardNo` and
`Slot`, so a glance at the STORAGE MACs and MGMT/COMPUTE MACs tables tells you
whether each plane's two ports are piled on one card or split across two. The
verdict here is the same one the dedicated "Determine card-level redundancy" check
below produces; that snippet is a standalone version for re-checking a single node.

You can view the intent-to-adapter mapping directly to confirm the
classification, including which physical card each adapter sits on. The
`Storage`-type intent's `NetAdapterNamesAsList` is the storage port list; the
combined management/compute intent (whose `IntentType` prints as a number such as
`10`) lists the management/compute adapters. Expanding one row per adapter lets us
attach the same friendly `CardNumber` (Card 1, Card 2, ...) and `Slot` you saw in
Step A, so you can confirm each intent's ports share a card. This runs across every
node in the cluster, so you can compare all nodes at once:

```powershell
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$intentRows = Invoke-Command -ComputerName $nodes -ScriptBlock {
    # Build a per-node card map: each distinct physical card (PCI seg:bus:dev) gets
    # a friendly "Card N" label, sorted so the numbering is stable on this node.
    # This is the SAME numbering scheme Step A uses, so the values line up.
    $cardMap = @{}; $i = 0
    foreach ($pci in (Get-NetAdapterHardwareInfo -ErrorAction SilentlyContinue |
            ForEach-Object { '{0:x4}:{1:x2}:{2:x2}' -f $_.Segment, $_.Bus, $_.Device } |
            Sort-Object -Unique)) {
        $i++; $cardMap[$pci] = "Card $i"
    }
    Get-NetIntent | ForEach-Object {
        $intent = $_
        # NetAdapterNamesAsList may be a real array or a single comma-joined string;
        # normalize to one name per element either way.
        $names = @($intent.NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
        foreach ($a in $names) {
            $hw  = Get-NetAdapterHardwareInfo -Name $a -ErrorAction SilentlyContinue
            $pci = if ($hw) { '{0:x4}:{1:x2}:{2:x2}' -f $hw.Segment, $hw.Bus, $hw.Device } else { '' }
            [pscustomobject]@{
                Node       = $env:COMPUTERNAME
                IntentName = $intent.IntentName
                IntentType = $intent.IntentType
                Adapter    = $a
                CardNumber = if ($pci -and $cardMap.ContainsKey($pci)) { $cardMap[$pci] } else { 'n/a' }
                Slot       = if ($hw -and $null -ne $hw.Slot -and $hw.Slot) { "Slot $($hw.Slot)" } elseif ($hw) { 'Onboard' } else { '' }
            }
        }
    }
} | Select-Object Node, IntentName, IntentType, Adapter, CardNumber, Slot
$intentRows | Sort-Object Node, IntentName, Adapter | Format-Table -AutoSize
```

A separate `Storage` intent alongside a combined management/compute intent is the
disaggregated case this section is written for. On a node with two dual-port
Mellanox cards, you will typically see the storage intent list two ports (one
card) and the management/compute intent list the other two ports (the second
card), even though all four ports report RDMA enabled.

> **About the "Other (not in ATC intent)" rows.** Some nodes have physical NICs
> that belong to no NetworkATC intent, for example Dell onboard LOM ports or a
> BMC-shared management port (often shown with a GUID name and a different
> OUI, frequently Disconnected). These are
> neither storage nor ATC-managed management/compute uplinks. The script tags them
> "Other" rather than sweeping them into the mgmt/compute list, so do not put their
> MACs on the storage-switch PFC lists. They are listed only so you can account for
> every physical port; if one is Up it is typically the host/BMC management LOM on a
> separate network, not a ToR storage-switch port.

> Topology reminder: if the cluster is **fully converged** instead (a single intent
> combining storage with management and compute, no separate `Storage` intent),
> every physical NIC is a storage port. Force PFC ON on all of them and do not set
> any port OFF. See "First, determine your topology" above.

#### Determine card-level redundancy (REDUNDANT vs NOT-REDUNDANT)

Now that you know which ports are storage and which are management/compute,
determine how those ports are spread across the physical Mellanox cards. This is a
**card-level** redundancy check, and it is specific to the firmware reset in Resolution Step 3:
`mlxfwreset` resets a whole card (both of its ports) at once, so what matters here
is whether a single full-card reset can be absorbed without taking a plane offline.

This is separate from, and does not contradict, the normal port, cable, and
top-of-rack switch redundancy your cluster already has. A plane with two ports
split across ToR-A and ToR-B (with SMB Multichannel on storage or SET failover on
management/compute) already survives a single port, cable, or switch failure
regardless of how the ports map to cards. The check below asks the narrower
question: does each plane also survive a *whole-card* event?

Two ports that share the same PCI Segment, Bus, and Device are the two ports of one
dual-port card. Record the result alongside the port map:

- **REDUNDANT (card-level)** (each plane has a port on two or more separate cards):
  resetting one card always leaves a surviving member in every plane, so SET
  failover and SMB Multichannel keep the node online during a live reset. Resolution Step 3 can
  be applied live without a drain.
- **NOT-REDUNDANT (card-level / single-card plane)** (both ports of a plane are on
  one card, for example both storage ports on one card and both management/compute
  ports on the other): a whole-card reset takes that entire plane down for the
  duration of the reset, including the management path if that card backs the
  management/compute plane, because there is no port on a second card to carry the
  traffic. The node must be drained before that card is reset. This says nothing
  about your everyday network redundancy, which remains intact; it only means a
  live whole-card reset would briefly drop the plane.

Run this once from any node; it loops over every node in the cluster with
`Get-ClusterNode` and `Invoke-Command`, then prints one clean row per node showing
how many cards back each plane and whether the node is REDUNDANT or NOT-REDUNDANT:

```powershell
# Two ports sharing the same PCI Segment:Bus:Device are one dual-port card.
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$cardRedundancy = Invoke-Command -ComputerName $nodes -ScriptBlock {
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    # Fully converged cluster (no dedicated Storage intent): every fabric NIC carries
    # storage. Match the Step A fallback so converged is not misreported as a
    # single-card (Storage cards: 0) storage plane. $converged drives the verdict below.
    $converged = -not $storageAdapters
    if ($converged) {
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $mgmtAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -notmatch 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }

    function Get-CardId([string]$Name) {
        $hw = Get-NetAdapterHardwareInfo -Name $Name -ErrorAction SilentlyContinue
        if ($hw) { '{0:x4}:{1:x2}:{2:x2}' -f $hw.Segment, $hw.Bus, $hw.Device }
    }

    $storageCards = @($storageAdapters | ForEach-Object { Get-CardId $_ } |
        Where-Object { $_ } | Sort-Object -Unique)
    $mgmtCards = @($mgmtAdapters | ForEach-Object { Get-CardId $_ } |
        Where-Object { $_ } | Sort-Object -Unique)

    # The card-level redundancy verdict (REDUNDANT/NOT-REDUNDANT) is useful on any
    # vendor, so we always show it. The reset ACTION (Step 3 Option 1/2/3) is
    # Mellanox-only, so on a node with no Mellanox NICs we still report the verdict
    # but mark the action n/a and point to the switch-side neighbor check.
    $hasMlx = @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.InterfaceDescription -match 'Mellanox|ConnectX|NVIDIA' }).Count -gt 0
    $isRedundant = (-not $converged) -and ($storageCards.Count -ge 2 -and $mgmtCards.Count -ge 2)
    [pscustomobject]@{
        Node            = $env:COMPUTERNAME
        'Storage cards' = $storageCards.Count
        'Mgmt cards'    = $mgmtCards.Count
        Verdict         = if ($converged) { 'CONVERGED' } elseif ($isRedundant) { 'REDUNDANT' } else { 'NOT-REDUNDANT' }
        'Reset action'  = if (-not $hasMlx)     { 'n/a; Step 3 reset/reboot is Mellanox-only (use switch-side neighbor check)' } elseif ($converged)   { 'DRAIN node first (converged: planes share cards; Option 2 or 3)' } elseif ($isRedundant) { 'Live reset OK (no drain)' } else                  { 'DRAIN node first (Option 2 or 3)' }
    }
} | Select-Object Node, 'Storage cards', 'Mgmt cards', Verdict, 'Reset action'

""
"==================== CARD-LEVEL REDUNDANCY VERDICT (firmware reset) ===================="
$cardRedundancy | Sort-Object Node | Format-Table -AutoSize
"'Storage cards' / 'Mgmt cards' = how many physical cards back the storage plane"
"and the management/compute plane on that node. NOT-REDUNDANT means at least one"
"of those planes has both its ports on a single card; resetting that card drops"
"the whole plane, so drain the node first. Port/cable/switch redundancy is"
"unaffected. If Reset action is n/a, the node has no Mellanox NICs: skip Step 3 on"
"that node, but still apply Steps 1 and 2."
"=============================================================================="
```

Note the verdict in your port map. The example in Step C is a NOT-REDUNDANT node
(both storage ports on one Mellanox card, both management/compute ports on the
other). "First, determine your topology" in Step 3 runs this same check again at remediation
time, so you can either carry the value forward or re-run it then.

### Step B: Correlate each host port to a physical switch port

How you map a port depends on its role, because storage and mgmt/compute NICs
behave very differently on the wire. Map storage ports by MAC; identify
mgmt/compute ports by host name and elimination.

**Storage ports: map by the switch MAC address table (reliable).** Storage NICs
are native, non-teamed adapters, so the host sources traffic from each storage
port's own MAC and the switch learns it on exactly one port. This gives a clean,
direct port mapping.

Windows prints a MAC address as `00-00-5E-00-53-A1`; Cisco NX-OS prints the same address as `0000.5e00.53a1`. Convert the host MAC to Cisco format before searching.

```
show mac address-table address 0000.5e00.53a1
```

The command returns the Cisco interface, such as `Ethernet1/21`, connected to the storage MAC. Repeat for every MAC in the STORAGE list.

> Tip: Before Resolution Step 3, the Mellanox firmware LLDP agent advertises each storage
> NIC's own MAC as the LLDP chassis ID, so storage MACs also appear directly in
> the switch LLDP neighbor table (`show lldp neighbors detail`). This is a
> convenient cross-check, but it disappears once you disable the firmware agent in
> Resolution Step 3, so capture storage mappings during planning if you want it.

**Mgmt/compute ports: identify by host and elimination, not by MAC.** Do not try
to map these by MAC. They are SET team members behind the vSwitch, so two things
work against a MAC-based lookup:

1. The switch MAC table learns the **floating vNIC/VM MACs**, which can move
   between member ports after a rehash or a link event, so they do not pin to one
   port.
2. The port's own **burned-in MAC is generally never learned**, because the
   vSwitch sources data frames from vNIC MACs (not the physical port MAC), and the
   only frames that carry the physical MAC (LLDP and DCBX) use a reserved multicast
   destination that the switch consumes rather than learns from.

The Windows LLDP agent (enabled by Step 1) does advertise these ports, but it sends
the host **System Name** (hostname) and a host-level chassis ID, not the physical
port MAC, so you cannot join an LLDP neighbor entry back to a specific row in your
MAC inventory. Instead, identify the mgmt/compute ports two ways:

- **LLDP neighbor** (`show lldp neighbors`): confirms which Cisco switch ports land on an Azure Local host, by System Name.
- **Elimination:** any host-connected port that is not in your storage port list
  is a mgmt/compute port.

Because the action on every mgmt/compute port is identical (PFC explicitly OFF),
you never need a per-port MAC correlation for them. Confirm the port reaches the
right host, then set it OFF.

### Step C: Build the port map and label the ports

Combine the results into a single table, then label the switch ports
accordingly. Example (a disaggregated node with one dual-port Mellanox card
dedicated to storage and a **second dual-port Mellanox card teamed for
management/compute**). The management/compute ports are RDMA-capable Mellanox
ports, but they are classified as management/compute because they are members of
the converged virtual switch, not because they lack RDMA:

| Node    | Host port (role source)      | MAC / identifier  | Role         | ToR / Port    | PFC policy | Mapped by               |
|---------|------------------------------|-------------------|--------------|---------------|------------|-------------------------|
| Node-01 | ethernet 3                   | 00-00-5E-00-53-01 | Storage      | ToR-A Eth1/22 | Forced ON  | MAC table               |
| Node-01 | ethernet 4                   | 00-00-5E-00-53-02 | Storage      | ToR-B Eth1/22 | Forced ON  | MAC table               |
| Node-01 | ethernet (vSwitch member)    | host "Node-01"    | Mgmt/Compute | ToR-A Eth1/5  | Off        | LLDP name / elimination |
| Node-01 | ethernet 2 (vSwitch member)  | host "Node-01"    | Mgmt/Compute | ToR-B Eth1/5  | Off        | LLDP name / elimination |

Note that only the two storage ports (one dual-port card) are storage, even
though all four Mellanox ports report RDMA enabled. The two management/compute
ports are the second Mellanox card, teamed into the converged virtual switch, so
they are identified by host name through LLDP rather than by MAC (their port MACs
are masked behind floating vNIC MACs, as explained in Step B). Because both
storage ports sit on one card and both management/compute ports sit on the other,
this node is **NOT-REDUNDANT at the card level** (see "Determine card-level
redundancy" in Step A): a whole-card reset drops the entire plane, so Resolution Step 3 must be
applied with the node drained. (Port and switch redundancy still exist: each plane
has two ports across ToR-A and ToR-B.) The "Storage" rows
give you the exact storage port list to force PFC ON in Resolution Step 2
with `priority-flow-control mode on` (optionally with `send-tlv`). The "Mgmt/Compute" rows are the ports to set explicitly PFC off in
Resolution Step 2. Applying a label or description to each Cisco switch port, such as
`description Storage-Node01`, makes the policy
self-documenting and reduces the risk of forcing PFC on the wrong port during
future maintenance.

## Diagnosis Steps

### Prerequisites: Mellanox Firmware Tools (WinMFT)

Several diagnosis and resolution steps below inspect or modify NIC firmware
settings using the Mellanox Firmware Tools (WinMFT). Install WinMFT on each
cluster node before starting, so the `mst` and `mlxconfig` commands are
available when the steps call for them. (If the cluster has no Mellanox NICs,
skip this and the Mellanox-specific steps.)

1. Download the Windows x64 WinMFT package from the
   [NVIDIA Firmware Tools page](https://network.nvidia.com/products/adapter-software/firmware-tools/).
   Pick the build that matches the node architecture (x64).
2. Copy the installer to each cluster node and run it interactively. On Azure
   Local nodes the WinMFT silent or unattended install does not complete
   correctly, so do not rely on a `/S`-style silent switch. Instead, connect to
   the node over RDP, launch the installer, and step through the GUI prompts to
   completion. Repeat on every cluster node.

   The tools install to `C:\Program Files\Mellanox\WinMFT`. Installing WinMFT
   does not require a node reboot and is safe to perform on production
   clusters.
3. Verify the install and enumerate NIC firmware devices on every node at once.
   Run this from any one node; it loops over the cluster with `Get-ClusterNode`
   and `Invoke-Command` and prints one row per node, so you can confirm WinMFT is
   present everywhere and see each node's Mellanox devices side by side. A node
   where WinMFT is missing shows `NOT INSTALLED` (go back to step 2 for it):

   ```powershell
   $nodes = (Get-ClusterNode).Name      # or list node names explicitly
   $winmft = Invoke-Command -ComputerName $nodes -ScriptBlock {
       $mstDir = 'C:\Program Files\Mellanox\WinMFT'
       $mst    = Join-Path $mstDir 'mst.exe'
       if (-not (Test-Path $mst)) {
           [pscustomobject]@{
               Node = $env:COMPUTERNAME; WinMFT = 'NOT INSTALLED'
               Devices = 0
               'Device names' = 'WinMFT not installed; stop and install it before continuing'
           }
           return
       }
       # mst.exe must run with the WinMFT folder as the working directory (it loads
       # sibling files from there); invoking it by full path makes 'mst status'
       # enumerate nothing. Push-Location replicates the known-working manual run.
       Push-Location $mstDir
       try {
           # Trim the long banner ("mst, mft 4.35.0-159 built on ...") to just the version.
           $ver = ((& .\mst.exe version 2>&1) | Select-Object -First 1)
           if ($ver -match 'mft\s+(\S+)') { $ver = $matches[1] }
           # Each NIC firmware device looks like mt4127_pciconf0; collect the distinct set.
           $devices = @((& .\mst.exe status 2>&1) |
               Select-String 'mt\d+_pciconf\d+' -AllMatches |
               ForEach-Object { $_.Matches.Value } | Sort-Object -Unique)
       }
       finally { Pop-Location }
       [pscustomobject]@{
           Node           = $env:COMPUTERNAME
           WinMFT         = $ver
           Devices        = $devices.Count
           'Device names' = if ($devices) { $devices -join ', ' } else { 'No Mellanox NICs on this host; firmware LLDP/DCBX is not host-readable (use switch-side check)' }
       }
   } | Select-Object Node, WinMFT, Devices, 'Device names'
   $winmft | Sort-Object Node | Format-Table -AutoSize -Wrap
   ```

   Expected output (one row per node):

   ```
   Node           WinMFT     Devices Device names
   ----           ------     ------- ------------
   ContosoNode-01 4.35.0-159       2 mt4125_pciconf0, mt4127_pciconf0
   ContosoNode-02 4.35.0-159       2 mt4125_pciconf0, mt4127_pciconf0
   ```

   Each `mt<model>_pciconfN` entry is one NIC (PCI function). On a two-NIC
   storage configuration you will typically see `pciconf0` and `pciconf1`.
   Use the exact device name from `mst status` in the firmware commands below.

   **Important:** The `mt<model>` prefix varies by NIC model (for example,
   `mt4125` = ConnectX-6 Dx, `mt4127` = ConnectX-6 Lx, `mt4129` = ConnectX-7).
   The firmware commands in this guide auto-discover every device by parsing
   `mst status`, so you normally do not need to type a device name. If you run a
   single `mlxconfig` command by hand, substitute the device name that
   `mst status` reports on your node. If a `mlxconfig` command returns no output,
    the two most common causes are: the node has no Mellanox NICs, in which case
    Step 3 does not apply (Steps 1 and 2 still do), or the device name used does not exist
   on the node. Append `2>&1` to the command (as shown below) so any "device not
   found" error is shown instead of hidden.

### Step 1: Confirm Mellanox ConnectX and RoCEv2 [READ-ONLY]

```powershell
# Identify the storage NICs, their vendor, and their RDMA transport on every node.
# Storage NICs come from the NetworkATC storage intent (authoritative), NOT from
# "RDMA enabled": converged management/compute ports can also be RDMA-enabled and
# would otherwise be misclassified as storage. Runs cluster-wide from one node.
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
Invoke-Command -ComputerName $nodes -ScriptBlock {
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    if (-not $storageAdapters) {
        # Fully converged cluster (no dedicated Storage intent): every fabric NIC
        # carries storage. Match the Step A fallback so converged is not misreported.
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $storageNics = Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $storageAdapters -contains $_.Name }

    $storageNics | ForEach-Object {
        $nic = $_
        # *NetworkDirectTechnology reports the RDMA transport (RoCEv2 vs iWARP).
        # Current Mellanox/NVIDIA ConnectX drivers populate this as RoCEv2 (ConnectX is
        # RoCE-only). If a given driver does not expose the property, the value is blank;
        # that fallback is handled below.
        $ndt = Get-NetAdapterAdvancedProperty -Name $nic.Name `
            -RegistryKeyword "*NetworkDirectTechnology" -ErrorAction SilentlyContinue

        [pscustomobject]@{
            Node                 = $env:COMPUTERNAME
            Name                 = $nic.Name
            InterfaceDescription = $nic.InterfaceDescription   # vendor and model
            RdmaTransport        = if ($ndt) { $ndt.DisplayValue } else { '(not reported by driver)' }
        }
    }
} | Select-Object Node, Name, InterfaceDescription, RdmaTransport |
    Sort-Object Node, Name | Format-Table -AutoSize
```

Expected output (one row per storage port, per node):

```
Node           Name       InterfaceDescription              RdmaTransport
----           ----       --------------------              -------------
ContosoNode-01 ethernet 3 Mellanox ConnectX-6 Dx Adapter #2 RoCEv2
ContosoNode-01 ethernet 4 Mellanox ConnectX-6 Dx Adapter    RoCEv2
ContosoNode-02 ethernet 3 Mellanox ConnectX-6 Dx Adapter #2 RoCEv2
ContosoNode-02 ethernet 4 Mellanox ConnectX-6 Dx Adapter    RoCEv2
```

Interpret the output:

- **In scope:** `InterfaceDescription` identifies Mellanox ConnectX and
  `RdmaTransport` reports **RoCEv2** on current drivers. ConnectX supports only RoCE,
  so RoCEv2 is the only valid transport here; if an older driver leaves the value
  blank ("not reported by driver"), treat it as RoCEv2 regardless. Either way PFC is
  required, so continue with Step 2. ConnectX is also the vendor that runs the
    competing firmware LLDP agent this guide addresses.
- **Non-Mellanox RoCEv2 NICs (for example, Intel E810 configured for RoCEv2):** continue. Steps 1 and 2 of Resolution still apply; only the Mellanox firmware procedure in Step 3 does not. Use the switch-side neighbor count in [Verification](#verification-after-remediation) to check for a competing firmware LLDP agent on these NICs.
- **Stop:** If storage uses iWARP, this TSG does not apply. Use the [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) and adapter-specific support guidance.

### Step 2: Check PFC Status on Host [READ-ONLY]

Paste this into one PowerShell terminal on one node; it queries every node in the
cluster and returns one row per storage NIC, plus that node's host-wide priority 3
flow-control setting:

```powershell
# Check PFC on every storage NIC across the cluster. Storage NICs come from the
# NetworkATC storage intent (authoritative), NOT from "RDMA enabled": converged
# management/compute ports can also be RDMA-enabled, and their PFC state should be
# OFF, so including them here would be misleading.
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$pfc = Invoke-Command -ComputerName $nodes -ScriptBlock {
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    if (-not $storageAdapters) {
        # Fully converged cluster (no dedicated Storage intent): every fabric NIC
        # carries storage. Match the Step A fallback so converged is not misreported.
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $storageNics = Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $storageAdapters -contains $_.Name }

    # Host-wide priority 3 flow control (applies to all adapters on this node).
    $hostPri3 = (Get-NetQosFlowControl |
        Where-Object { $_.Priority -eq 3 }).Enabled

    foreach ($nic in $storageNics) {
        $ofc = (Get-NetAdapterQos -Name $nic.Name).OperationalFlowControl
        [pscustomobject]@{
            Node                   = $env:COMPUTERNAME
            NIC                    = $nic.Name
            OperationalFlowControl = ($ofc -join '; ')
            'Host Pri3 FC'         = $hostPri3
        }
    }
} | Select-Object Node, NIC, OperationalFlowControl, 'Host Pri3 FC'
$pfc | Sort-Object Node, NIC | Format-Table -AutoSize
```

Expected output when PFC is healthy (one row per storage NIC, per node):

```
Node           NIC        OperationalFlowControl Host Pri3 FC
----           ---        ---------------------- ------------
ContosoNode-01 ethernet 3 Priority 3 Enabled             True
ContosoNode-01 ethernet 4 Priority 3 Enabled             True
ContosoNode-02 ethernet 3 Priority 3 Enabled             True
ContosoNode-02 ethernet 4 Priority 3 Enabled             True
```

Interpret the output:
- **GOOD:** every storage NIC's `OperationalFlowControl` reads `Priority 3 Enabled`
  = PFC is active on that port.
- **GOOD:** `Host Pri3 FC` is `True` on each node = host-wide priority 3 flow
  control is configured.
- **BAD:** a storage NIC not showing `Priority 3 Enabled`, or `Host Pri3 FC` is
  `False` on a node = PFC is not active there.
  Check the NetworkATC intent status to confirm whether the storage intent
  applied its QoS policy successfully (run on the affected node):

  ```powershell
  # List all intents and their types (the storage intent has IntentType 'Storage')
  Get-NetIntent | Select-Object IntentName, IntentType

  # Resolve the storage intent name automatically and check its status
  $storageIntent = Get-NetIntent |
      Where-Object { $_.IntentType -match 'Storage' } |
      Select-Object -First 1 -ExpandProperty IntentName

  if (-not $storageIntent) {
      Write-Warning "No storage intent found on this host."
  } else {
      Get-NetIntentStatus |
          Where-Object { $_.IntentName -eq $storageIntent } |
          Format-List IntentName, ConfigurationStatus, ProvisioningStatus, Host
  }
  ```

  > Note: `IntentType` is a bit-flag enum, so a combined intent prints as a
  > number (for example `10` for management+compute) while a dedicated storage
  > intent prints as `Storage`. The `-match 'Storage'` filter above matches
  > either form, so you do not need to read the number.

  `ConfigurationStatus = Success` and `ProvisioningStatus = Completed` mean the
  intent (including its PFC/QoS policy) applied. Any other state, or a
  `Retrying`/`Failed` status, indicates the QoS policy did not apply and is why
  Priority 3 is not enabled. Re-run the intent or inspect the per-host error
  before continuing.

### Step 3: Check for Dual LLDP Agents [READ-ONLY]

The Mellanox part requires WinMFT (see Prerequisites above). Paste this into one
PowerShell terminal on one node; it checks every node and distills the result to
one short row per item, so you do not have to read the raw multi-scope LLDP dump.
The Windows LLDP check covers both ATC planes (storage and management/compute) and
adds a `Role` column. The post-reboot bug toggles the Windows LLDP agent host-wide
rather than per port, so listing both planes makes that visible at a glance: when a
node is affected, every ATC uplink flips together. iDRAC/LOM ports (not in any ATC
intent) are excluded so they do not add noise:

```powershell
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$lldp = Invoke-Command -ComputerName $nodes -ScriptBlock {
    # Both ATC planes from the NetworkATC intents (authoritative): storage and
    # management/compute. Listing both shows the Windows agent's reach across every
    # ATC-managed uplink and keeps iDRAC/LOM ports (in no intent) out of the result.
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    if (-not $storageAdapters) {
        # Fully converged cluster (no dedicated Storage intent): every fabric NIC
        # carries storage. Match the Step A fallback so converged is not misreported.
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $mgmtAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -notmatch 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }

    # Windows LLDP agent: Get-NetLldpAgent returns one row per Scope (3 per NIC),
    # all with the same Status. Collapse to a single state per ATC NIC.
    # Note: read .Status (the friendly ScriptProperty: Enabled/Disabled), NOT
    # .AdminStatus (the raw uint32, e.g. 3 = RxTx) which renders as an integer.
    function Get-WinLldpRow($name, $role) {
        $agent = Get-NetLldpAgent -NetAdapterName $name -ErrorAction SilentlyContinue |
            Select-Object -First 1
        [pscustomobject]@{
            Node  = $env:COMPUTERNAME
            Check = 'Windows LLDP agent'
            Role  = $role
            Item  = $name
            State = if ($agent) { "$($agent.Status)" } else { '(not present)' }
        }
    }
    $win = @()
    foreach ($a in $storageAdapters) { $win += Get-WinLldpRow $a 'Storage' }
    foreach ($a in $mgmtAdapters)    { $win += Get-WinLldpRow $a 'Mgmt/Compute' }

    # Mellanox FW LLDP TX: one row per card + port (P1/P2). OFF(0) = disabled (good).
    $fw = @()
    $mstDir = 'C:\Program Files\Mellanox\WinMFT'
    # Physical NIC models present; used to make an out-of-scope result explicit.
    $nonMlx = @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.InterfaceDescription -notmatch 'Mellanox|ConnectX|NVIDIA|Remote NDIS|USB' } |
        ForEach-Object { $_.InterfaceDescription -replace '\s*#\d+\s*$', '' } | Sort-Object -Unique)
    function New-FwNote($text) {
        [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Mellanox FW LLDP TX'
            Role = ''; Item = '(firmware agent)'; State = $text }
    }
    if (-not (Test-Path (Join-Path $mstDir 'mst.exe'))) {
        $fw += New-FwNote 'WinMFT not installed; firmware state not host-readable (use switch-side neighbor check)'
    } else {
        Push-Location $mstDir
        try {
            $devices = @((& .\mst.exe status 2>&1) |
                Select-String 'mt\d+_pciconf\d+' -AllMatches |
                ForEach-Object { $_.Matches.Value } | Sort-Object -Unique)
            if (-not $devices) {
                $what = if ($nonMlx) { "No Mellanox NICs ($($nonMlx -join ', '))" } else { 'No Mellanox NICs' }
                $fw += New-FwNote "$what; firmware state not host-readable (use switch-side neighbor check)"
            }
            foreach ($dev in $devices) {
                foreach ($l in ((& .\mlxconfig.exe -d $dev query 2>&1) |
                        Select-String 'LLDP_NB_TX_MODE_P\d')) {
                    if ($l.Line -match 'LLDP_NB_TX_MODE_(P\d)\s+(\S+)') {
                        $fw += [pscustomobject]@{
                            Node  = $env:COMPUTERNAME
                            Check = 'Mellanox FW LLDP TX'
                            Role  = ''
                            Item  = "$dev $($matches[1])"
                            State = $matches[2]
                        }
                    }
                }
            }
        }
        finally { Pop-Location }
    }
    $win + $fw
} | Select-Object Node, Check, Role, Item, State
$lldp | Sort-Object Node, Check, Role, Item | Format-Table -AutoSize
```

Example output from a cluster where the two nodes are in different states. Node
ContosoNode-01 is correct (Windows agent on, firmware agent off). Node ContosoNode-02 has the
post-reboot bug: the Windows agent is Disabled on every ATC plane and the firmware
agent is transmitting (`ALL(2)`), so the only LLDP speaker is the firmware agent:

```
Node           Check               Role         Item               State
----           -----               ----         ----               -----
ContosoNode-01 Mellanox FW LLDP TX              mt4125_pciconf0 P1 OFF(0)
ContosoNode-01 Mellanox FW LLDP TX              mt4125_pciconf0 P2 OFF(0)
ContosoNode-01 Mellanox FW LLDP TX              mt4127_pciconf0 P1 OFF(0)
ContosoNode-01 Mellanox FW LLDP TX              mt4127_pciconf0 P2 OFF(0)
ContosoNode-01 Windows LLDP agent  Mgmt/Compute ethernet           Enabled
ContosoNode-01 Windows LLDP agent  Mgmt/Compute ethernet 2         Enabled
ContosoNode-01 Windows LLDP agent  Storage      ethernet 3         Enabled
ContosoNode-01 Windows LLDP agent  Storage      ethernet 4         Enabled
ContosoNode-02 Mellanox FW LLDP TX              mt4125_pciconf0 P1 ALL(2)
ContosoNode-02 Mellanox FW LLDP TX              mt4125_pciconf0 P2 ALL(2)
ContosoNode-02 Mellanox FW LLDP TX              mt4127_pciconf0 P1 ALL(2)
ContosoNode-02 Mellanox FW LLDP TX              mt4127_pciconf0 P2 ALL(2)
ContosoNode-02 Windows LLDP agent  Mgmt/Compute ethernet           Disabled
ContosoNode-02 Windows LLDP agent  Mgmt/Compute ethernet 2         Disabled
ContosoNode-02 Windows LLDP agent  Storage      ethernet 3         Disabled
ContosoNode-02 Windows LLDP agent  Storage      ethernet 4         Disabled
```

Interpret the output per node (the desired end state is the Windows agent Enabled
and every firmware `ALL(2)` turned to `OFF(0)`):
- **GOOD (single agent):** `Windows LLDP agent` = `Enabled` on every ATC NIC AND
  every `Mellanox FW LLDP TX` row = `OFF(0)`. Only the Windows agent speaks (node ContosoNode-01 above).
- **BAD (dual-agent state):** `Windows LLDP agent` = `Enabled` AND any
  `Mellanox FW LLDP TX` row = `ALL(2)`. Both agents transmit; this is the conflict
  this guide addresses. Apply Resolution Step 3 to disable the firmware agent.
- **BAD (wrong agent / post-reboot bug):** `Windows LLDP agent` = `Disabled` across
  both planes (as on node ContosoNode-02 above), usually with firmware `ALL(2)`. Because the
  bug is host-wide, the storage and mgmt/compute rows flip together. The Windows
  agent was turned off by the post-reboot bug (fixed in Azure Local 12.2607),
  leaving the firmware agent as the only speaker. Re-enable the Windows agent per
  Resolution Step 1, then disable the firmware agent per Resolution Step 3.
- Per-node differences are normal: a fix applied on one node does not change the
  others, so expect nodes to be in different states until every node is remediated.

### Step 4: Check DCBX State on Cisco NX-OS [READ-ONLY]

> **Which ports?** Use the storage port list from the port map you built in
> "Mapping NIC Roles to Switch Ports" (Step C). Substitute each storage port for
> `<port>` below and repeat per storage port.

```
show lldp dcbx interface ethernet 1/<port>
```

Interpret the output:
- **GOOD:** `Detected: IEEE 802.1` = correct dialect, DCBX should converge.
- **BAD:** `Detected: CIN` = the switch is not detecting an IEEE DCBX peer on this port; PFC auto will not converge (force PFC at the switch instead, Step 2).

### Step 5: Check PFC Status on Cisco NX-OS [READ-ONLY]

> **Which ports?** Check the storage ports from your port map (Mapping NIC Roles
> to Switch Ports, Step C). These are the ports where PFC must be active.

```
show interface priority-flow-control
```

Interpret the output:
- **GOOD:** `Mode On, Oper On` = PFC is forced and working (not affected by DCBX issues).
- **BAD:** `Mode Auto, Oper Off` = PFC depends on DCBX and is not converging.

### Step 6: Check Mellanox NIC Firmware DCBX Settings [READ-ONLY]

With WinMFT installed (see Prerequisites above), paste this into one PowerShell
terminal on one node. It queries every node in the cluster and distills the result
to the three actionable firmware toggles per card port (P1/P2), instead of the full
`mlxconfig` dump. The read-only DCBX capability bits (`DCBX_IEEE`, `DCBX_CEE`,
`DCBX_WILLING`) are intentionally omitted: they cannot be changed and are not what
you act on here. What matters is whether the firmware LLDP/DCBX agent is off:

```powershell
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$fwDcbx = Invoke-Command -ComputerName $nodes -ScriptBlock {
    $mstDir = 'C:\Program Files\Mellanox\WinMFT'
    # Physical NIC models present; used to make an out-of-scope result explicit.
    $nonMlx = @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.InterfaceDescription -notmatch 'Mellanox|ConnectX|NVIDIA|Remote NDIS|USB' } |
        ForEach-Object { $_.InterfaceDescription -replace '\s*#\d+\s*$', '' } | Sort-Object -Unique)
    function New-Note($text) {
        [pscustomobject]@{
            Node = $env:COMPUTERNAME; Device = $text
            Port = ''; FW_LLDP_TX = 'n/a'; FW_LLDP_RX = 'n/a'; FW_DCBX = 'n/a'
        }
    }
    if (-not (Test-Path (Join-Path $mstDir 'mst.exe'))) {
        New-Note 'WinMFT NOT INSTALLED. If this is a Mellanox cluster install WinMFT; otherwise firmware LLDP/DCBX is not host-readable (use the switch-side neighbor check).'
        return
    }
    # Pull a single firmware value (e.g. LLDP_NB_TX_MODE_P1) out of an mlxconfig query.
    function Get-Val($queryLines, $key) {
        $m = $queryLines | Select-String "$key\s+(\S+)" | Select-Object -First 1
        if ($m) { $m.Matches[0].Groups[1].Value } else { '' }
    }
    Push-Location $mstDir
    try {
        $devices = @((& .\mst.exe status 2>&1) |
            Select-String 'mt\d+_pciconf\d+' -AllMatches |
            ForEach-Object { $_.Matches.Value } | Sort-Object -Unique)
        if (-not $devices) {
            # WinMFT is installed but mst found no Mellanox devices. The firmware
            # check does not apply to this node.
            $what = if ($nonMlx) { "No Mellanox NICs (this host has $($nonMlx -join ', '))." } else         { 'No Mellanox NICs on this host.' }
            New-Note "$what Firmware check skipped; Step 3 does not apply to this node (Steps 1 and 2 still do)."
            return
        }
        foreach ($dev in $devices) {
            $q = (& .\mlxconfig.exe -d $dev query 2>&1)
            foreach ($p in 'P1', 'P2') {
                [pscustomobject]@{
                    Node       = $env:COMPUTERNAME
                    Device     = $dev
                    Port       = $p
                    FW_LLDP_TX = Get-Val $q "LLDP_NB_TX_MODE_$p"   # want OFF(0)
                    FW_LLDP_RX = Get-Val $q "LLDP_NB_RX_MODE_$p"   # want OFF(0)
                    FW_DCBX    = Get-Val $q "LLDP_NB_DCBX_$p"      # want False(0)
                }
            }
        }
    }
    finally { Pop-Location }
} | Select-Object Node, Device, Port, FW_LLDP_TX, FW_LLDP_RX, FW_DCBX
$fwDcbx | Sort-Object Node, Device, Port | Format-Table -AutoSize
```

Expected output when the firmware agent is correctly disabled:

```
Node           Device          Port FW_LLDP_TX FW_LLDP_RX FW_DCBX
----           ------          ---- ---------- ---------- -------
ContosoNode-01 mt4125_pciconf0 P1   OFF(0)     OFF(0)     False(0)
ContosoNode-01 mt4125_pciconf0 P2   OFF(0)     OFF(0)     False(0)
ContosoNode-01 mt4127_pciconf0 P1   OFF(0)     OFF(0)     False(0)
ContosoNode-01 mt4127_pciconf0 P2   OFF(0)     OFF(0)     False(0)
ContosoNode-02 mt4125_pciconf0 P1   OFF(0)     OFF(0)     False(0)
ContosoNode-02 mt4125_pciconf0 P2   OFF(0)     OFF(0)     False(0)
ContosoNode-02 mt4127_pciconf0 P1   OFF(0)     OFF(0)     False(0)
ContosoNode-02 mt4127_pciconf0 P2   OFF(0)     OFF(0)     False(0)
```

Interpret the output (per row):
- **GOOD:** `FW_LLDP_TX` = `OFF(0)`, `FW_LLDP_RX` = `OFF(0)`, and `FW_DCBX` =
  `False(0)`. The firmware LLDP/DCBX agent is off; only the Windows agent speaks.
- **BAD:** `FW_LLDP_TX` = `ALL(2)` (firmware LLDP transmitting, dual-agent risk) or
  `FW_DCBX` = `True(1)` (firmware DCBX active). Apply Resolution Step 3 to disable the firmware
  agent on the affected cards.

## Resolution

The resolution is a single procedure carried out as three sequential steps, in the
order below. Do **not** perform them out of order:

- **Step 1** establishes a durable host LLDP identity, so a storage port is never
  left with no LLDP speaker.
- **Step 2** forces PFC statically on the switch, so PFC no longer depends on DCBX
  negotiation.
- **Step 3** removes the firmware LLDP/DCBX agent. Because PFC is already pinned on
  the switch (Step 2) and a durable host LLDP speaker is already in place (Step 1),
  removing the firmware agent cannot drop lossless behavior on the storage fabric.

(All step numbers in this section refer to the Resolution steps below, not to the Diagnosis Steps.) Complete all three steps, in order, only after the diagnostics confirm this TSG's Mellanox ConnectX and Cisco NX-OS failure state.

### Step 1: Ensure the Windows LLDP Agent Is Durably Enabled (Willing = False) [LOW RISK]

> **RUN CLUSTER-WIDE FROM ONE NODE.** This is a host-side control-plane change
> with no NIC reset and no link drop, so it is safe to apply to every node at once.
> Paste it into one elevated PowerShell terminal on one node; it fans out to all
> nodes via `Invoke-Command`. (This differs from Step 3, which resets the NIC and
> therefore must run locally on one node at a time.)

Apply this first. Before removing the NIC firmware LLDP agent (Step 3), make sure
the Windows LLDP agent is reliably present on the storage NICs and survives
reboots. If you disable the firmware agent while the Windows agent is not
durable, a later reboot can leave a storage port with no LLDP speaker at all.

Azure Local's pre-deployment Environment Validator enables the Windows LLDP
agent. However, on the affected builds that enablement is written only to the
active (in-memory) state and is lost when the node reboots, which silently
disables the Windows LLDP agent and removes the host DCBX peer until it is
re-enabled. Microsoft has confirmed this behavior as a known issue and is
delivering the platform fix in Azure Local 12.2607 (see below for which clusters
the fix covers).

**Which clusters need this toggle.** The platform fix applies
only to clusters **newly deployed** on Azure Local 12.2607 or later. A cluster
that was originally deployed on an earlier build and then **updated** to 12.2607
or later does **not** inherit the durable enablement, because the fix takes
effect during the initial deployment-time validation. Such updated clusters
still require this toggle. In short:

- Newly deployed on 12.2607 or later: no toggle needed.
- Deployed on an earlier build (whether or not later updated to 12.2607+):
  apply this toggle.

**If you are not sure which case applies, apply the toggle.** It is idempotent and
safe to re-apply, including on a cluster that already has the durable platform fix;
re-asserting the durable state and Willing = False posture causes no harm.

Use the following one-time toggle, applied to every node, to write a durable LLDP
agent state that survives reboot and to retain the local DCBX `Willing = False`
posture. This local setting does not cause the Windows LLDP agent to advertise DCBX TLVs. The command targets the ATC-managed fabric uplinks (the storage
and management/compute ports). It deliberately does not enable LLDP on the
iDRAC/BMC USB NIC (a GUID-named Remote NDIS adapter that is always Up but has no
switch peer). Use `Set-NetLldpAgent` only; do not use
`Enable-NetLldpAgent`. `Enable-NetLldpAgent` writes only to the active store, so
its effect is wiped on the next reboot, while `Set-NetLldpAgent` writes a
persistent state. The `Disable` then `Set` bounce below is required:
`Set-NetLldpAgent` only writes the persistent state when `AdminStatus` actually
changes, so the agent is forced to `Disabled` first, then set to `Enabled`. If
`Set-NetLldpAgent` is not available on an older build, do not improvise a
persistent enable: the durable-state toggle does not apply on that build, so
track the platform fix (12.2607 or later, 24H2-based) instead and rely on the
forced-PFC step (Step 2), which protects PFC regardless of host LLDP state.

```powershell
$nodes = (Get-ClusterNode).Name      # or list node names explicitly
$result = Invoke-Command -ComputerName $nodes -ScriptBlock {
    # Enable the Windows LLDP agent only on the ATC-managed fabric uplinks (storage
    # and management/compute), taken from the NetworkATC intents (authoritative).
    # We deliberately do NOT blanket-enable on "every Up physical adapter": that also
    # picks up the iDRAC/BMC USB NIC (a GUID-named Remote NDIS device that is always
    # Up but has no switch peer), which has no reason to run an LLDP agent.
    $atcAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    $fabricNics = Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.Status -eq 'Up' -and $atcAdapters -contains $_.Name }

    if (-not $fabricNics) {
        Write-Warning "$($env:COMPUTERNAME): no Up ATC-managed adapters found."
    }

    foreach ($nic in $fabricNics) {
        # Durably enable the Windows LLDP agent. The Disable -> Set bounce makes the
        # enable persist across reboots (Set-NetLldpAgent writes the persistent state
        # only when AdminStatus changes).
        Set-NetLldpAgent -NetAdapterName $nic.Name -AdminStatus Disabled -ErrorAction SilentlyContinue
        Set-NetLldpAgent -NetAdapterName $nic.Name -AdminStatus Enabled  -ErrorAction Stop

        # Retain the local DCBX Willing=False posture; this does not enable DCBX TLV transmission.
        Set-NetQosDcbxSetting -InterfaceAlias $nic.Name -Willing $false -Confirm:$false -ErrorAction SilentlyContinue
    }

    # Confirm: Get-NetLldpAgent returns 3 Scope rows per NIC, all with the same
    # status. Collapse to one row per NIC. Read .Status (friendly ScriptProperty:
    # Enabled/Disabled), not .AdminStatus (raw uint32 that renders as an integer).
    foreach ($nic in $fabricNics) {
        $agent = Get-NetLldpAgent -NetAdapterName $nic.Name -ErrorAction SilentlyContinue |
            Select-Object -First 1
        [pscustomobject]@{
            Node        = $env:COMPUTERNAME
            NIC         = $nic.Name
            AdminStatus = if ($agent) { "$($agent.Status)" } else { '(not present)' }
        }
    }
} | Select-Object Node, NIC, AdminStatus
$result | Sort-Object Node, NIC | Format-Table -AutoSize
```

Every NIC should report `AdminStatus = Enabled`. Example output on the two-node
cluster (`ethernet`/`ethernet 2` are the mgmt/compute ports, `ethernet 3`/`ethernet 4`
the storage ports):

```
Node           NIC        AdminStatus
----           ---        -----------
ContosoNode-01 ethernet   Enabled
ContosoNode-01 ethernet 2 Enabled
ContosoNode-01 ethernet 3 Enabled
ContosoNode-01 ethernet 4 Enabled
ContosoNode-02 ethernet   Enabled
ContosoNode-02 ethernet 2 Enabled
ContosoNode-02 ethernet 3 Enabled
ContosoNode-02 ethernet 4 Enabled
```

**Effect:** The Windows LLDP agent remains `Enabled` on the storage NICs across
reboots without requiring a scheduled task (validated on a ConnectX-6 Dx node
through a full Suspend / Restart / Resume cluster reboot cycle), and the host
local DCBX Willing flag remains False. In the validated state, the Windows LLDP agent still transmits bare LLDP without DCBX TLVs.

**Confirm durability before proceeding to Step 3.** Reboot one node (or wait for
a planned reboot), then verify `Get-NetLldpAgent` still reports
`AdminStatus = Enabled` on the storage NICs. Only after the Windows LLDP agent
is confirmed durable should you disable the firmware LLDP agent in Step 3.

**Note:** This is an interim workaround, not a supported configuration. It can
be retired only on clusters newly deployed on Azure Local 12.2607 or later,
which carry the platform fix and persist the Windows LLDP agent
state by default. Clusters deployed on an earlier build still need this toggle
even after updating to 12.2607 or later. It is unrelated to the switch-side
forced-PFC step (Step 2), which protects PFC regardless of host LLDP state and
should still be applied.

### Step 2: Force PFC on the Switch [LOW RISK]

> **DO THIS BEFORE STEP 3.** Pinning PFC statically here means PFC no longer
> depends on DCBX negotiation, so the later removal of the firmware DCBX agent
> (Step 3) cannot drop lossless behavior on the storage fabric.

> **Scope guard:** This step's commands are Cisco NX-OS commands. Stop if the storage links are switchless. For Aruba CX, use the AOS-CX command listed in [Affected Configurations](#affected-configurations). For another switch operating system, use its supported configuration guidance.

Configure PFC to be enforced locally on each **storage port**, independent
of DCBX negotiation. This is the single most impactful step and works
regardless of the host LLDP configuration. Force PFC ON for priority 3 on the
storage ports, and set the compute and management ports **explicitly OFF**
(see the dedicated step below); compute and management ports do not carry RDMA
traffic on a disaggregated design. If you have not yet identified which switch
ports are the storage ports, work through the "Mapping NIC Roles to Switch
Ports" section first to build the storage port list.

> **Which ports?** Apply the commands below to the **"Storage" rows** of the port
> map you built in "Mapping NIC Roles to Switch Ports" (Step C). Those rows give
> you the exact storage switch ports per node and ToR. Apply forced PFC ON to
> every storage port; do not apply it to any mgmt/compute port.

**Precheck:** On each mapped storage port **and** each mapped management/compute port, capture the current interface configuration and PFC state. This step changes both port groups, so keep this output for both as the rollback source.

```console
show running-config interface ethernet 1/<port>
show interface priority-flow-control | include Ethernet1/<port>
```

Stop if the port map is incomplete, the interface is not storage-facing, or the active QoS policy does not map storage to priority 3. See [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) for the complete design and Cisco NX-OS policy.

**Change:** Replace the example range with the exact storage ports from the port map.

```
interface ethernet 1/21-36
  priority-flow-control mode on
```
Note: Replace `ethernet 1/21-36` with the actual storage port range from the
"Storage" rows of your port map. Storage ports are typically labeled
`Switched-Storage` in the switch configuration. `priority-flow-control mode on` is
the remediation: it forces PFC locally, which is what removes the dependency on DCBX
negotiation. If your baseline also advertises the PFC TLV over LLDP, as the
[Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) example does, you
can keep or add the optional `send-tlv` keyword (`priority-flow-control mode on send-tlv`).
`send-tlv` only controls TLV advertisement; it does not change whether PFC is forced on.

**Set compute and management ports explicitly OFF:**

> **Which ports?** Apply the commands below to the **"Mgmt/Compute" rows** of the
> port map (Mapping NIC Roles to Switch Ports, Step C). These are the ports that
> get PFC explicitly OFF.

On a disaggregated design, set PFC explicitly OFF on the management and compute
ports. This aligns with Microsoft's traffic-class model (management and VM/compute
traffic is in the default class, which is PFC-disabled), and keeps these ports
out of DCBX negotiation entirely so they cannot be affected by the same PFC
auto-negotiation issue that affects storage ports. Use the "Mgmt/Compute" rows
from the port map to identify these ports.

Cisco NX-OS:
```
interface ethernet 1/1-20
  priority-flow-control mode off
```
> **Special case (converged topology):** Do NOT set ports OFF if the deployment
> is fully converged (a single intent where the same physical NICs carry storage,
> compute, and management). On a converged port, the storage priority shares the
> physical link, so PFC must remain forced ON. The "Mapping NIC Roles to Switch
> Ports" section tells you which model you have. Guest (in-VM) RDMA is not an
> exception: Guest RDMA is not supported on Azure Local, so tenant VM and AKS Arc
> traffic on a disaggregated compute port never needs PFC.

> **Caveat (host SMB Direct over converged adapters).** If the deployment runs host
> SMB Direct (for example, RDMA-accelerated Live Migration) over converged
> compute/management adapters, setting those ports explicitly OFF makes that RDMA
> traffic lossy. On such deployments, treat the converged ports like storage ports
> (PFC forced ON for the RDMA priority) rather than OFF.

**Expected result and verification:** Every storage port reports `Mode On, Oper On`. Stop before Step 3 if any storage port remains operationally off.

```
show interface priority-flow-control
```

**Save the configuration only after verification succeeds.** Forced PFC above is applied to the running config only.
Persist it so a later switch reload (power event, firmware upgrade) does not revert
PFC to its default while the NIC firmware agent stays disabled, which would silently
drop losslessness on the storage fabric with no DCBX fallback:

```console
copy running-config startup-config
```

**Rollback:** Restore the captured interface configuration on **both** port groups: the storage ports and the management/compute ports. Verify each restored interface with `show interface priority-flow-control`, then persist the restored state with `copy running-config startup-config`, so a later reload does not bring back the forced configuration. If the prior state was PFC auto mode, stop the remediation after the rollback, because Step 3 requires forced PFC to remain operational.

**Effect:** PFC is always on for the RDMA priority class, regardless of
LLDP or DCBX state. ETS and Application Priority are still configured
statically on both host and switch, so DCBX negotiation is not needed for
any DCB parameter.

### Step 3: Disable the Mellanox Firmware LLDP Agent [MEDIUM RISK]

> **THIS STEP APPLIES ONLY TO MELLANOX ConnectX NICs.** The code blocks below use the Mellanox WinMFT tooling (`mst`, `mlxconfig`,
> `mlxfwreset`). The preflight script in this step prints a `NIC CHECK:` line that
> tells you whether this node has Mellanox NICs. If it reports none, **skip Step 3**
> on that node; Steps 1 and 2 still apply, and the switch-side neighbor count in
> [Verification](#verification-after-remediation) shows whether another firmware agent
> is still transmitting. Do not apply these firmware commands to another adapter family.

> **COMPLETE STEP 1 AND STEP 2 FIRST.** This step removes the firmware DCBX/LLDP agent,
> which is what currently negotiates PFC with the switch. Make sure the durable
> Windows LLDP agent is in place (Step 1) and that PFC is forced statically on the
> switch (Step 2) **before** running this. With PFC already pinned on the switch,
> removing the firmware agent cannot drop lossless behavior on the storage fabric.

> **RUN LOCALLY ON EACH AFFECTED NODE, ONE NODE AT A TIME.** Unlike the read-only
> diagnostics earlier in this guide (which fan out from one node with
> `Invoke-Command`), this is a disruptive firmware change: it resets the NIC, so it
> must be run from a PowerShell session **on the node being changed** (RDP into that
> node), and it must be done one node at a time, not fanned out across the cluster.
> Apply it only to the nodes that Diagnosis Step 3 and Diagnosis Step 6 flagged with firmware
> LLDP `ALL(2)`. A node already showing `OFF(0)` on every card is done; skip it. (In
> the worked example, node ContosoNode-01 is already `OFF(0)` and needs no change, while node
> ContosoNode-02 shows `ALL(2)` and is the node to remediate here.)

> **MANDATORY STORAGE-HEALTH GATE (read-only).** Before remediating a node, and again
> after each `Resume-ClusterNode` (Options 2 and 3) before you touch the next node,
> confirm S2D is fully healthy and no repair/resync is in flight. Draining a node
> moves its VM and CSV roles but does **not** remove its disks from the storage pool,
> so S2D starts a resync after `Resume-ClusterNode`. Advancing to the next node while
> that resync is still running compromises two nodes' copies of the same data at once
> and can drop a volume below its resiliency threshold (CSV offline). Draining does
> not protect storage resiliency; only this check does.

```powershell
# Run on the node before remediating it, and after each Resume-ClusterNode before
# moving on. Proceed only when every virtual disk is Healthy/OK and Get-StorageJob
# is empty (no repair or resync running). This block is read-only.
$vdBad = Get-VirtualDisk -ErrorAction SilentlyContinue |
    Where-Object { $_.HealthStatus -ne 'Healthy' -or $_.OperationalStatus -ne 'OK' }
$jobs  = @(Get-StorageJob -ErrorAction SilentlyContinue)
if ($vdBad -or $jobs) {
    Write-Warning "Storage is not fully healthy or a repair/resync is in progress. Do NOT proceed until all virtual disks are Healthy/OK and Get-StorageJob is empty."
    $vdBad | Format-Table FriendlyName, HealthStatus, OperationalStatus -AutoSize
    $jobs  | Format-Table Name, JobState, BytesProcessed, BytesTotal -AutoSize
} else {
    Write-Host "Storage healthy and no active repair/resync. Safe to proceed on this node."
}
```

With the Windows LLDP agent confirmed durable (Step 1), disable the firmware LLDP
agent so the Windows agent becomes the sole LLDP speaker on each storage port.
This eliminates the dual-agent race condition. The `mlxconfig` change is written
to NIC firmware (NVM) and persists across reboots, but it takes effect only after
the NIC is reset. Depending on the ConnectX generation, that reset is a live
`mlxfwreset` PCIe card reset, a warm/OS reboot, or (on ConnectX-4 Lx) a cold power
cycle. See NIC generation determines how the firmware change activates below before
you pick an option.

#### How card-level redundancy decides which option is safe

A live `mlxfwreset` resets a whole card (both of its ports) at once. What matters
is therefore not how many ToR switches you have, but how many physical cards back
each traffic plane. The two pictures below show the same four uplinks wired two
different ways. The detection script that follows tells you which one you have.

**Case A: single card per plane (this cluster). NOT card-redundant.**

```
                          NODE
   +------------------------+   +------------------------+
   | Card 1  ConnectX-6 Dx  |   | Card 2  ConnectX-6 Lx  |
   |    STORAGE plane       |   |   MGMT / COMPUTE plane |
   |   P1           P2      |   |   P1           P2      |
   +----+------------+------+   +----+------------+------+
        |            |              |            |
        v            v              v            v
      ToR_A        ToR_B          ToR_A        ToR_B

   Storage plane = Card 1 only.  Reset Card 1 and ALL storage drops.
   Mgmt plane    = Card 2 only.  Reset Card 2 and ALL mgmt drops.

   Each plane still criss-crosses to BOTH ToRs (switch and port redundant),
   but each plane rides a SINGLE card. That is NOT card-redundant, so a
   no-drain card reset (Option 1) would take a whole plane offline.
   You must drain the node first: use Option 2 or Option 3.
```

**Case B: each plane split across two cards. Card-redundant.**

```
                          NODE
   +------------------------+   +------------------------+
   | Card 1  ConnectX-6     |   | Card 2  ConnectX-6     |
   |   P1           P2      |   |   P1           P2      |
   |  STORAGE      MGMT     |   |  STORAGE      MGMT     |
   +----+------------+------+   +----+------------+------+
        |            |              |            |
        v            v              v            v
      ToR_A        ToR_B          ToR_B        ToR_A

   Storage plane = Card 1 P1 + Card 2 P1.  Spans BOTH cards.
   Mgmt plane    = Card 1 P2 + Card 2 P2.  Spans BOTH cards.

   Reset Card 1 and Card 2 still carries a live port in each plane (and
   vice versa). That is card-redundant, so a gated no-drain card reset
   (Option 1) is safe: one card per plane always survives.
```

**First, determine your topology, then choose an activation method.** A live
`mlxfwreset` performs a PCIe reset of one Mellanox card at a time. Whether a PCIe card reset is
non-disruptive depends on how each traffic plane (storage and
management/compute) is spread across the physical cards. Run this on the node to
see which case applies:

```powershell
# NIC CHECK: does this node have Mellanox NICs, and is the WinMFT tooling present?
# Step 3, and every code block in it, applies only to Mellanox NICs.
$mellanoxNics = Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
    Where-Object { $_.InterfaceDescription -match 'Mellanox|ConnectX|NVIDIA' }
$winMftPresent = Test-Path 'C:\Program Files\Mellanox\WinMFT\mst.exe'
if (-not $mellanoxNics) {
    "NIC CHECK: No Mellanox NICs detected on this node."
    "  Step 3 is Mellanox-specific and does NOT apply here. Skip Step 3 on this node."
    "  Steps 1 (durable Windows LLDP) and 2 (forced PFC) still apply to this cluster."
    "  The card-level topology verdict below is skipped automatically on this node."
} elseif (-not $winMftPresent) {
    "NIC CHECK: Mellanox NICs present, but WinMFT (mst.exe) is not installed."
    "  Install WinMFT (see Prerequisites) on this node before running the Option commands below."
} else {
    "NIC CHECK: Mellanox NICs present and WinMFT is installed. Ready to proceed."
}
""

# How many distinct Mellanox cards back each traffic plane on this node?
# Two ports sharing the same PCI Segment/Bus/Device are one dual-port card.
# This card-level redundancy verdict only governs the Step 3 PCIe card reset, so it
# is computed only when Mellanox NICs are present. Otherwise, skip Step 3 on this node.
if (-not $mellanoxNics) {
    "TOPOLOGY VERDICT: not computed on this node (no Mellanox NICs)."
    "  Step 3's Option 1/2/3 PCIe card reset and reboot procedures are Mellanox-only,"
    "  so the card-level redundancy verdict does not apply here."
    "  Skip Step 3 on this node. Do not run the firmware commands below."
} else {
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    # Fully converged cluster (no dedicated Storage intent): every fabric NIC carries
    # storage. Match the Step A fallback so converged is not misreported as a
    # single-card storage plane. $converged drives a converged-specific verdict below.
    $converged = -not $storageAdapters
    if ($converged) {
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $mgmtAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -notmatch 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }

    function Get-CardId([string]$Name) {
        $hw = Get-NetAdapterHardwareInfo -Name $Name -ErrorAction SilentlyContinue
        if ($hw) { '{0:x4}:{1:x2}:{2:x2}' -f $hw.Segment, $hw.Bus, $hw.Device }
    }

    $phys = Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.Status -eq 'Up' }
    $storageCards = @($phys | Where-Object { $storageAdapters -contains $_.Name } |
        ForEach-Object { Get-CardId $_.Name } | Where-Object { $_ } | Sort-Object -Unique)
    $mgmtCards = @($phys | Where-Object { $mgmtAdapters -contains $_.Name } |
        ForEach-Object { Get-CardId $_.Name } | Where-Object { $_ } | Sort-Object -Unique)

    if ($converged) {
        "Fully converged topology: storage, compute, and management share the same"
        "$($storageCards.Count) card(s)."
        ""
        "VERDICT: CONVERGED."
        if ($storageCards.Count -ge 2) {
            "  Every plane rides every card, so a gated live PCIe card reset would keep"
            "  traffic up on a surviving card. But on a converged design that card also"
            "  carries live VM and management traffic, so draining first avoids any blip."
        } else {
            "  All traffic rides a single card; resetting it drops every plane."
        }
        "  ACTION: Drain the node first, then use Option 2 (drain + live PCIe card reset)"
        "          or Option 3 (drain + reboot). Do NOT use Option 1 on a converged node."
    } elseif ($storageCards.Count -ge 2 -and $mgmtCards.Count -ge 2) {
        "Storage plane spans $($storageCards.Count) card(s)."
        "Mgmt/Compute plane spans $($mgmtCards.Count) card(s)."
        ""
        "VERDICT: REDUNDANT (card-level)."
        "  Each plane spans 2 or more cards."
        "  A gated live PCIe card reset keeps both planes up."
        "  ACTION: Option 1 (live PCIe card reset, no drain) is safe."
    } else {
        "Storage plane spans $($storageCards.Count) card(s)."
        "Mgmt/Compute plane spans $($mgmtCards.Count) card(s)."
        ""
        "VERDICT: NOT-REDUNDANT (card-level / SINGLE-CARD PLANE)."
        "  At least one plane is on a single card."
        "  Do NOT use Option 1."
        "  ACTION: Drain the node first, then use Option 2 (drain + live PCIe card reset)"
        "          or Option 3 (drain + reboot)."
        "  Port and switch redundancy are unaffected."
    }
}
```

**Your topology verdict decides which reset/reboot options are safe. The table lists
Options 1 to 3 from least to most conservative (fastest to slowest); Option 4 instead
stages the change and defers activation to a scheduled solution update.** Pick one, then
go to that option's section below and run it from top to bottom. Each option section is
self-contained, so you never need to read the other three.

| Option | Drain node first? | Activation method | Node stays online during the change? | Speed | When to use it |
|--------|-------------------|-------------------|--------------------------------------|-------|----------------|
| Option 1 | No | Live PCIe card reset, one card at a time | Yes, throughout | Fastest | Only when the verdict is REDUNDANT |
| Option 2 | Yes | Live PCIe card reset, one card at a time | No, the node is drained | Medium | Any topology; the recommended choice for a single-card plane |
| Option 3 | Yes | Full node reboot | No, the node is drained and rebooted | Slowest | Any topology; the most conservative fallback |
| Option 4 | The update drains each node | Ride a scheduled solution update's per-node reboots | No, the update reboots each node | No extra reboot | ConnectX-6 (warm-activating NICs) with a solution update planned; zero extra maintenance window |

**How to choose:**

- **Verdict REDUNDANT (each plane spans 2 or more cards):** all three reset/reboot
  options (1 to 3) are safe. Option 1 is fastest and needs no drain; pick Option 2 or
  Option 3 only if you would rather drain the node first.
- **Verdict NOT-REDUNDANT (single-card plane):** do **not** use Option 1, because a
  PCIe card reset would take a whole traffic plane down. You must drain first, then
  use Option 2 (recommended) or Option 3.
- **Option 2 versus Option 3 (when you must drain):** Option 2 is faster and keeps
  the node up after a short per-card interruption; choose Option 3 instead when a
  live level-3 PCIe card reset is not supported on the NIC or firmware (the loop
  stops with a non-zero exit), or when you simply prefer a full node reboot.
- **Option 4 (defer to a scheduled solution update):** on ConnectX-6 (Lx and Dx), or
  any generation where a warm/OS reboot activates the change, you can STAGE the change
  now and let a planned Azure Local solution update activate it through the update's own
  per-node reboots, one reboot per node, with no separate maintenance window. Not for
  ConnectX-4 Lx (a warm reboot does not activate it there). See Option 4 below.

Options 1 to 3 reach the same end state immediately: the firmware LLDP/DCBX agent
disabled on every Mellanox card on the node. They differ only in how the change is
activated (a live PCIe card reset versus a full node reboot) and whether the node is
drained first. Option 4 stages the identical change and defers activation to a scheduled
solution update's per-node reboots. Run your chosen option on the node being remediated.

**Workload impact of each option** (what the running cluster feels while you activate the change):

- **Option 1 (REDUNDANT topology only):** the live PCIe card reset briefly drops the two ports on the card being reset, but because each plane spans two cards, a surviving card keeps every plane up. Storage RDMA rides the surviving storage port (SMB Multichannel re-establishes), and running VMs keep running on the surviving management/compute port, so there is no node outage and no storage-availability gap. The node is never drained.
- **Options 2 and 3 (any topology):** the drain is what protects the workload. `Suspend-ClusterNode -Drain` live-migrates running VMs off the node and moves storage (CSV) ownership away before the storage plane drops, so resetting a single-card plane (Option 2) or rebooting the node (Option 3) causes no VM interruption and no storage-availability loss. The node itself is out of service for its own local role during the change; the rest of the cluster keeps serving.
- **Option 4 (deferred to a solution update):** no workload impact beyond what the solution update already incurs. The update drains and reboots each node in turn (live-migrating VMs and moving storage ownership as part of normal rolling servicing), and the staged firmware change simply rides those reboots.

In every option, wait for S2D to return fully healthy (`Get-StorageJob` empty, all virtual disks Healthy) before advancing to the next node, per the readiness gate below.

#### NIC generation determines how the firmware change activates

The redundancy verdict above decides whether you must drain the node (Option 1
versus Option 2 or 3). A second, independent factor decides whether a plain reboot
is enough to activate the staged change or a stronger reset is required: the
ConnectX generation. The `mlxconfig` value is written to NVM the same way on every
generation; they differ only in the event that makes the staged NextBoot value take
effect. This was validated in-house by staging an `mlxconfig` delta and re-reading
the Current versus NextBoot columns after each activation method.

| NIC generation | Warm / OS reboot activates it? | Cold power cycle needed? | `mlxfwreset -l3` PCIe reset activates it (no reboot)? |
|---|---|---|---|
| ConnectX-4 Lx | No | Yes | Yes |
| ConnectX-5 Ex | Yes | Not needed | Yes |
| ConnectX-6 Lx | Yes | Not needed | Yes |
| ConnectX-6 Dx | Yes | Not needed | Yes |
| ConnectX-7 | Yes | Not needed | Yes |

What this means for the four options:

- **ConnectX-6 Lx and ConnectX-6 Dx:** a warm/OS reboot activates the change, so all
  four options work as written. Option 3's `Restart-Computer` activates it, and so do
  the node reboots that a normal Azure Local rolling solution update performs (Option 4),
  so a staged firmware-LLDP change is applied by the update one reboot per node, with no
  extra reboot and no cold power cycle.
- **ConnectX-4 Lx:** a warm/OS reboot does NOT activate the change; the staged value
  stays pending. Use Option 1 or Option 2 (the `mlxfwreset -l3` PCIe reset, which
  activates it with no reboot), or, on the reboot path, perform a COLD power cycle
  (full power off, then on, for example from the BMC/iDRAC) rather than
  `Restart-Computer`. A plain warm `Restart-Computer` in Option 3 leaves a
  ConnectX-4 Lx card still advertising firmware LLDP, and for the same reason Option 4
  (which relies on the update's warm reboots) will not activate it on ConnectX-4 Lx.
- **ConnectX-5 Ex and ConnectX-7:** a warm/OS reboot activates the change, and so does the
  `mlxfwreset -l3` PCIe reset with no reboot. Both behave like ConnectX-6, so all four
  options work as written.

Both `mlxfwreset`-based options need the WinMFT tooling (see Prerequisites: Mellanox Firmware Tools).

#### Stage the firmware setting before activation

Run this block once on the node before selecting an activation option. It writes the disabled LLDP/DCBX setting to NVM on every Mellanox card. The write is non-disruptive; the current firmware state does not change until one of the activation options resets or reboots the card.

```powershell
# Requires WinMFT (Mellanox Firmware Tools).
$mstDir = 'C:\Program Files\Mellanox\WinMFT'
if (-not (Test-Path (Join-Path $mstDir 'mst.exe'))) {
    # WinMFT is not installed. Say why, and whether Step 3 applies to this node.
    if (Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $_.InterfaceDescription -match 'Mellanox|ConnectX|NVIDIA' }) {
        Write-Warning "WinMFT (mst.exe) is not installed, but this node has Mellanox NICs. Install WinMFT (see Prerequisites) and re-run this block."
    } else {
        Write-Host "No Mellanox NICs on this node. Step 3 is Mellanox-specific and does not apply here; skip it. Steps 1 and 2 still apply to this cluster."
    }
} else {
    Push-Location $mstDir
    try {
        # Discover all Mellanox firmware devices on this node from `mst status`.
        $devices = @(
            (.\mst.exe status 2>&1) |
                Select-String -Pattern 'mt\d+_pciconf\d+' -AllMatches |
                ForEach-Object { $_.Matches.Value } |
                Sort-Object -Unique
        )

        if (-not $devices) {
            Write-Host "No Mellanox devices found via 'mst status'. Step 3 does not apply to this node; skip it. Steps 1 and 2 still apply to this cluster."
        }

        # Write the setting to NVM on each device (both ports). Persists across reboots;
        # not yet active until the NIC receives a PCIe card reset below.
        $failed = @()
        foreach ($dev in $devices) {
            Write-Host "Writing firmware LLDP/DCBX-off setting to $dev ..."
            .\mlxconfig.exe -y -d $dev set LLDP_NB_TX_MODE_P1=0 LLDP_NB_TX_MODE_P2=0 LLDP_NB_RX_MODE_P1=0 LLDP_NB_RX_MODE_P2=0 LLDP_NB_DCBX_P1=0 LLDP_NB_DCBX_P2=0
            if ($LASTEXITCODE -ne 0) {
                Write-Warning "mlxconfig returned exit code $LASTEXITCODE for $dev."
                $failed += $dev
            }
        }

        if ($failed) {
            Write-Error ("STAGING FAILED on: $($failed -join ', '). Do NOT reset or reboot any card. " +
                "Fix the error above and re-run this block until every device succeeds.")
        } elseif ($devices) {
            Write-Host "Staging succeeded on every device: $($devices -join ', ')."
        }
    } finally {
        Pop-Location
    }
}
```

Confirm the block prints `Staging succeeded on every device`. If it prints `STAGING FAILED`, stop before resetting or rebooting a card. Re-run Diagnosis Step 6 to record the current and next-boot values.

#### Option 1: Live PCIe card reset, no drain (REDUNDANT topology only)

Use this only if the check above reported REDUNDANT and the shared staging step succeeded. Each plane spans two or more cards, so a single PCIe card reset at a time leaves a surviving card in every plane and the node stays online throughout.

**1. Activate it with a live PCIe card reset, one card at a time.** This performs a level-3 PCIe reset of each
Mellanox card and waits for both traffic planes to fully recover before moving to
the next card, so only one card is ever offline at once. The card itself is offline
only briefly during the reset, but a port can take longer to relink at the switch,
so the loop polls for real recovery and waits up to 180 seconds per card. If a live
level-3 PCIe card reset is not supported on this NIC or firmware, `mlxfwreset` exits
non-zero and the loop stops; switch to Option 3 instead (the NVM setting is already
saved and activates on the next boot).

```powershell
# Requires WinMFT. The NVM write above must have completed on this node first.
$mstDir = 'C:\Program Files\Mellanox\WinMFT'
if (-not (Test-Path (Join-Path $mstDir 'mst.exe'))) {
    # WinMFT is not installed. Say why, and whether Step 3 applies to this node.
    if (Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $_.InterfaceDescription -match 'Mellanox|ConnectX|NVIDIA' }) {
        Write-Warning "WinMFT (mst.exe) is not installed, but this node has Mellanox NICs. Install WinMFT (see Prerequisites) and re-run this block."
    } else {
        Write-Host "No Mellanox NICs on this node. Step 3 is Mellanox-specific and does not apply here; skip it. Steps 1 and 2 still apply to this cluster."
    }
} else {
    Push-Location $mstDir

    # Re-discover the Mellanox devices on this node.
    $devices = @(
        (.\mst.exe status 2>&1) |
            Select-String -Pattern 'mt\d+_pciconf\d+' -AllMatches |
            ForEach-Object { $_.Matches.Value } |
            Sort-Object -Unique
    )

    if (-not $devices) {
        Write-Warning "No Mellanox devices found via 'mst status'. Nothing to reset on this node."
    }

    $resetRecoveryTimeout = 180  # max seconds to wait for a plane to fully recover after a reset
    $resetPollInterval    = 5    # how often to re-check recovery while waiting

    # Identify the adapters in each traffic plane from the NetworkATC intents, so we
    # wait for BOTH planes (storage and management/compute) to recover after each
    # reset rather than guessing a fixed delay or assuming "RDMA enabled" means
    # storage (converged mgmt/compute Mellanox ports are RDMA-capable too).
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    # Fully converged cluster (no dedicated Storage intent): every fabric NIC carries
    # storage. Match the Step A fallback so the storage recovery gate below is
    # meaningful (otherwise $storageAdapters is empty and the gate is trivially true).
    if (-not $storageAdapters) {
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $mgmtAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -notmatch 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }

    function Get-UpCount([string[]]$Names) {
        @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $Names -contains $_.Name -and $_.Status -eq 'Up' }).Count
    }
    function Get-DownNames([string[]]$Names) {
        @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $Names -contains $_.Name -and $_.Status -ne 'Up' } |
            Select-Object -ExpandProperty Name)
    }

    # Default gateway, used as a management-plane reachability check between resets.
    $gateway = Get-NetRoute -DestinationPrefix '0.0.0.0/0' -ErrorAction SilentlyContinue |
        Sort-Object RouteMetric | Select-Object -First 1 -ExpandProperty NextHop

    $baselineStorage = Get-UpCount $storageAdapters
    $baselineMgmt    = Get-UpCount $mgmtAdapters
    # Capture the SMB Multichannel baseline. A healthy node often sits at 0 channels
    # at rest, so require recovery back to this baseline rather than a hard-coded 1.
    $baselineSmb     = @(Get-SmbMultichannelConnection -ErrorAction SilentlyContinue).Count

    for ($i = 0; $i -lt $devices.Count; $i++) {
        $dev = $devices[$i]
        Write-Host "Activating firmware change on $dev via live PCIe card reset ..."

        # Pin the reset to level 3 (a PCIe card reset). Without an explicit level,
        # mlxfwreset picks a default that may not be a PCIe reset: live-patch (which
        # would not activate the NVM change) or, on firmware where neither live-patch
        # nor PCIe reset is available, a warm reboot that would crash this node's
        # workload. Pinning level 3 removes the ambiguity and fails cleanly (non-zero
        # exit) when a live card reset is unsupported, so we can stop and fall back to Option 3.
        .\mlxfwreset.exe -y -d $dev --level 3 reset
        if ($LASTEXITCODE -ne 0) {
            $notReset = @($devices[$i..($devices.Count - 1)])
            Write-Warning ("STOPPED: mlxfwreset returned exit code $LASTEXITCODE for $dev. A live level-3 PCIe card reset is not supported on this NIC or firmware (or it failed). " +
                "Cards NOT reset: $($notReset -join ', '). " +
                "The NVM setting is already saved and activates on the next boot. " +
                "This node was NOT drained (Option 1). Switch to Option 3: drain this node, reboot it to activate the firmware change, then resume it.")
            break
        }

        # Verify BOTH planes recover after EVERY card (including the last) before
        # touching the next card, so only one card is ever down at a time. Poll for
        # real recovery (storage and mgmt/compute adapters back to their baseline Up
        # count, SMB Multichannel not below baseline, and the default gateway
        # reachable); $resetRecoveryTimeout is only the ceiling.
        Write-Host "Waiting for both planes to recover after $dev ..."
        $deadline = (Get-Date).AddSeconds($resetRecoveryTimeout)
        do {
            Start-Sleep -Seconds $resetPollInterval
            $upStorage = Get-UpCount $storageAdapters
            $upMgmt    = Get-UpCount $mgmtAdapters
            $smb       = @(Get-SmbMultichannelConnection -ErrorAction SilentlyContinue).Count
            $gwOk      = if ($gateway) {
                Test-Connection -ComputerName $gateway -Count 1 -Quiet -ErrorAction SilentlyContinue
            } else { $true }
            $recovered = ($upStorage -ge $baselineStorage) -and
                         ($upMgmt -ge $baselineMgmt) -and
                         ($smb -ge $baselineSmb) -and $gwOk
        } until ($recovered -or (Get-Date) -gt $deadline)

        $status = "storage $upStorage/$baselineStorage, mgmt/compute $upMgmt/$baselineMgmt, SMB channels $smb/$baselineSmb, gateway $(if($gwOk){'ok'}else{'unreachable'})"
        if ($recovered) {
            Write-Host "Both planes recovered after $dev ($status)."
        } else {
            # A plane did not return to baseline within the timeout. Stop here so we
            # never reset the next card while a plane is still degraded.
            $downStorage = Get-DownNames $storageAdapters
            $downMgmt    = Get-DownNames $mgmtAdapters
            $downParts = @()
            if ($downStorage) { $downParts += "storage [$($downStorage -join ', ')]" }
            if ($downMgmt)    { $downParts += "mgmt/compute [$($downMgmt -join ', ')]" }
            $downText = if ($downParts) { $downParts -join '; ' } else { 'none by name (a plane is below its baseline Up count for another reason)' }
            $notYetReset = if ($i -lt $devices.Count - 1) { @($devices[($i + 1)..($devices.Count - 1)]) } else { @() }
            $notYetText  = if ($notYetReset) { $notYetReset -join ', ' } else { 'none (this was the last card)' }

            Write-Warning ("STOPPED after resetting $dev. A traffic plane did not return to its baseline within $resetRecoveryTimeout s ($status). " +
                "Port(s) still down: $downText. " +
                "Card just reset (this is the card whose port did not come back; it may need a second reset): $dev. " +
                "Cards not yet reset: $notYetText. " +
                "This node was NOT drained (Option 1), so the affected plane is degraded but still up on its surviving card. Do NOT reset any more cards. " +
                "NEXT STEPS: (1) Find out why the down port(s) above did not relink within $resetRecoveryTimeout s: check the cable/SFP and the switch port for that adapter, run 'Get-NetAdapter -Name <name>' and 'Get-NetAdapterHardwareInfo -Name <name>', and review the System event log around the reset time. " +
                "(2) To finish safely, switch to Option 3: drain this node, reboot it to activate the firmware change on the remaining cards, then resume it. A second PCIe reset of the already-reset card ($dev) is harmless: a PCIe reset is idempotent and the NVM setting is already written.")
            break
        }
    }

    Pop-Location
}
```

> **Important during the live PCIe card reset.** On a converged SET design the
> management/compute plane often rides Mellanox ports too, so when the loop resets
> that card your RDP or SSH session to the node stalls and reconnects on its own.
> Run this option from an out-of-band path (the server's iDRAC, BMC, or KVM
> console) or from a session that tolerates a brief reconnect. The recovery poll
> keeps a surviving card in every plane between resets. If a plane does not return
> to its baseline within the timeout, the loop stops itself and prints exactly
> which card and which port did not recover, which cards were not yet reset, and
> what to do next; follow that guidance before doing anything else. If redundancy
> turns out thinner than expected, switch to Option 2 and drain the node first.

The node was not drained, so there is nothing to resume. Option 1 is complete.

#### Option 2: Drain, then live PCIe card reset (recommended for single-card plane)

Use this if the check above reported NOT-REDUNDANT (single-card plane). Draining
first means the brief per-card interruptions during the live PCIe card reset have no
workload to affect, while you keep the fast live activation (no reboot). The shared staging step above must have completed successfully.

**1. Drain the node.**

```powershell
Suspend-ClusterNode -Name $env:COMPUTERNAME -Drain -Wait
```

**2. Activate it with a live PCIe card reset, one card at a time.** This performs a level-3 PCIe reset of each
Mellanox card and waits for both traffic planes to fully recover before moving to
the next card. Because the node is drained, these interruptions affect no workload.
The card itself is offline only briefly during the reset, but a port can take longer
to relink at the switch, so the loop polls for real recovery and waits up to 180
seconds per card. If a live level-3 PCIe card reset is not supported on this NIC or
firmware, `mlxfwreset` exits non-zero and the loop stops; switch to Option 3 (reboot
the drained node to activate the change on boot), then continue to the resume
command.

```powershell
# Requires WinMFT. The NVM write above must have completed on this node first.
$mstDir = 'C:\Program Files\Mellanox\WinMFT'
if (-not (Test-Path (Join-Path $mstDir 'mst.exe'))) {
    # WinMFT is not installed. Say why, and whether Step 3 applies to this node.
    if (Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $_.InterfaceDescription -match 'Mellanox|ConnectX|NVIDIA' }) {
        Write-Warning "WinMFT (mst.exe) is not installed, but this node has Mellanox NICs. Install WinMFT (see Prerequisites) and re-run this block."
    } else {
        Write-Host "No Mellanox NICs on this node. Step 3 is Mellanox-specific and does not apply here; skip it. Steps 1 and 2 still apply to this cluster."
    }
} else {
    Push-Location $mstDir

    # Re-discover the Mellanox devices on this node.
    $devices = @(
        (.\mst.exe status 2>&1) |
            Select-String -Pattern 'mt\d+_pciconf\d+' -AllMatches |
            ForEach-Object { $_.Matches.Value } |
            Sort-Object -Unique
    )

    if (-not $devices) {
        Write-Warning "No Mellanox devices found via 'mst status'. Nothing to reset on this node."
    }

    $resetRecoveryTimeout = 180  # max seconds to wait for a plane to fully recover after a reset
    $resetPollInterval    = 5    # how often to re-check recovery while waiting

    # Identify the adapters in each traffic plane from the NetworkATC intents, so we
    # wait for BOTH planes (storage and management/compute) to recover after each
    # reset rather than guessing a fixed delay or assuming "RDMA enabled" means
    # storage (converged mgmt/compute Mellanox ports are RDMA-capable too).
    $storageAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -match 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }
    # Fully converged cluster (no dedicated Storage intent): every fabric NIC carries
    # storage. Match the Step A fallback so the storage recovery gate below is
    # meaningful (otherwise $storageAdapters is empty and the gate is trivially true).
    if (-not $storageAdapters) {
        $storageAdapters = @((Get-NetIntent).NetAdapterNamesAsList) |
            ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    }
    $mgmtAdapters = @((Get-NetIntent |
        Where-Object { $_.IntentType -notmatch 'Storage' }).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ }

    function Get-UpCount([string[]]$Names) {
        @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $Names -contains $_.Name -and $_.Status -eq 'Up' }).Count
    }
    function Get-DownNames([string[]]$Names) {
        @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
            Where-Object { $Names -contains $_.Name -and $_.Status -ne 'Up' } |
            Select-Object -ExpandProperty Name)
    }

    # Default gateway, used as a management-plane reachability check between resets.
    $gateway = Get-NetRoute -DestinationPrefix '0.0.0.0/0' -ErrorAction SilentlyContinue |
        Sort-Object RouteMetric | Select-Object -First 1 -ExpandProperty NextHop

    $baselineStorage = Get-UpCount $storageAdapters
    $baselineMgmt    = Get-UpCount $mgmtAdapters
    # Capture the SMB Multichannel baseline. A healthy node often sits at 0 channels
    # at rest, so require recovery back to this baseline rather than a hard-coded 1.
    $baselineSmb     = @(Get-SmbMultichannelConnection -ErrorAction SilentlyContinue).Count

    for ($i = 0; $i -lt $devices.Count; $i++) {
        $dev = $devices[$i]
        Write-Host "Activating firmware change on $dev via live PCIe card reset ..."

        # Pin the reset to level 3 (a PCIe card reset). Without an explicit level,
        # mlxfwreset picks a default that may not be a PCIe reset: live-patch (which
        # would not activate the NVM change) or, on firmware where neither live-patch
        # nor PCIe reset is available, a warm reboot. The node is drained, but pinning
        # level 3 removes the ambiguity and still fails cleanly (non-zero exit) when a
        # live card reset is unsupported, so we can stop and fall back to Option 3.
        .\mlxfwreset.exe -y -d $dev --level 3 reset
        if ($LASTEXITCODE -ne 0) {
            $notReset = @($devices[$i..($devices.Count - 1)])
            Write-Warning ("STOPPED: mlxfwreset returned exit code $LASTEXITCODE for $dev. A live level-3 PCIe card reset is not supported on this NIC or firmware (or it failed). " +
                "Cards NOT reset: $($notReset -join ', '). " +
                "The NVM setting is already saved and activates on the next boot, so the node is still drained: do NOT run the resume command yet. " +
                "Use Option 3 (reboot the drained node) to activate the firmware change, then resume the node.")
            break
        }

        # Verify BOTH planes recover after EVERY card (including the last) before
        # touching the next card, so only one card is ever down at a time. Poll for
        # real recovery (storage and mgmt/compute adapters back to their baseline Up
        # count, SMB Multichannel not below baseline, and the default gateway
        # reachable); $resetRecoveryTimeout is only the ceiling.
        Write-Host "Waiting for both planes to recover after $dev ..."
        $deadline = (Get-Date).AddSeconds($resetRecoveryTimeout)
        do {
            Start-Sleep -Seconds $resetPollInterval
            $upStorage = Get-UpCount $storageAdapters
            $upMgmt    = Get-UpCount $mgmtAdapters
            $smb       = @(Get-SmbMultichannelConnection -ErrorAction SilentlyContinue).Count
            $gwOk      = if ($gateway) {
                Test-Connection -ComputerName $gateway -Count 1 -Quiet -ErrorAction SilentlyContinue
            } else { $true }
            $recovered = ($upStorage -ge $baselineStorage) -and
                         ($upMgmt -ge $baselineMgmt) -and
                         ($smb -ge $baselineSmb) -and $gwOk
        } until ($recovered -or (Get-Date) -gt $deadline)

        $status = "storage $upStorage/$baselineStorage, mgmt/compute $upMgmt/$baselineMgmt, SMB channels $smb/$baselineSmb, gateway $(if($gwOk){'ok'}else{'unreachable'})"
        if ($recovered) {
            Write-Host "Both planes recovered after $dev ($status)."
        } else {
            # A plane did not return to baseline within the timeout. Stop here so we
            # never reset the next card while a plane is still degraded.
            $downStorage = Get-DownNames $storageAdapters
            $downMgmt    = Get-DownNames $mgmtAdapters
            $downParts = @()
            if ($downStorage) { $downParts += "storage [$($downStorage -join ', ')]" }
            if ($downMgmt)    { $downParts += "mgmt/compute [$($downMgmt -join ', ')]" }
            $downText = if ($downParts) { $downParts -join '; ' } else { 'none by name (a plane is below its baseline Up count for another reason)' }
            $notYetReset = if ($i -lt $devices.Count - 1) { @($devices[($i + 1)..($devices.Count - 1)]) } else { @() }
            $notYetText  = if ($notYetReset) { $notYetReset -join ', ' } else { 'none (this was the last card)' }

            Write-Warning ("STOPPED after resetting $dev. A traffic plane did not return to its baseline within $resetRecoveryTimeout s ($status). " +
                "Port(s) still down: $downText. " +
                "Card just reset (this is the card whose port did not come back; it may need a second reset): $dev. " +
                "Cards not yet reset: $notYetText. " +
                "The node is still drained, so do NOT run the resume command yet. " +
                "NEXT STEPS: (1) Find out why the down port(s) above did not relink within $resetRecoveryTimeout s: check the cable/SFP and the switch port for that adapter, run 'Get-NetAdapter -Name <name>' and 'Get-NetAdapterHardwareInfo -Name <name>', and review the System event log around the reset time. " +
                "(2) Once that port shows Up again, re-run this whole sequence from the storage-health gate. Re-resetting the already-reset card ($dev) is harmless: a PCIe reset is idempotent and the NVM setting is already written. The loop then continues through the cards not yet reset ($notYetText). Alternatively, use Option 3: reboot the drained node to activate the firmware change on the remaining cards, then resume it.")
            break
        }
    }

    Pop-Location
}
```

> **Important during the live PCIe card reset.** Because the node is drained, no workload is
> affected, but on a converged SET design your interactive RDP or SSH session to
> the node still stalls and reconnects when the management/compute card resets, so
> run this option from an out-of-band path (the server's iDRAC, BMC, or KVM
> console) if you want to watch it. Wait for the loop to report both planes
> recovered before moving on. If a plane does not return to its baseline within the
> timeout, the loop stops itself and prints exactly which card and which port did
> not recover, which cards were not yet reset, and what to do next; the node stays
> drained, so follow that guidance before running the resume command below.

**3. After all resets complete, return the node to service.**

```powershell
Resume-ClusterNode -Name $env:COMPUTERNAME -Failback Immediate
```

Option 2 is complete.

> **Before the next node.** Re-run the storage-health gate from the top of Step 3 and
> wait until every virtual disk is Healthy/OK and `Get-StorageJob` is empty before
> remediating the next node. The resync that `Resume-ClusterNode` triggers must finish
> first; do not advance while it is still running.

#### Option 3: Drain, then reboot (any topology, most conservative)

Use this on any topology, including a single-card plane, when you prefer a reboot
over a live PCIe card reset (for example, if `mlxfwreset` reports that a live PCIe card reset is not
supported on this NIC or firmware). On ConnectX-6 (Lx and Dx) the firmware change
activates on a warm/OS reboot, so there is no PCIe card reset loop. On ConnectX-4 Lx a
warm reboot does NOT activate it: use Option 1 or Option 2 instead, or substitute a
COLD power cycle for the `Restart-Computer` in step 3 (see NIC generation determines
how the firmware change activates). The shared staging step above must have completed successfully.

**1. Drain the node.**

```powershell
Suspend-ClusterNode -Name $env:COMPUTERNAME -Drain -Wait
```

**2. Reboot the node.** On ConnectX-6 (Lx and Dx) the staged setting activates
during this boot. On ConnectX-4 Lx a warm `Restart-Computer` will NOT activate it:
perform a cold power cycle (full power off, then on) instead, or use Option 1 or
Option 2.

```powershell
Restart-Computer -Force
```

**3. After the node rejoins the cluster, return it to service.**

```powershell
Resume-ClusterNode -Name $env:COMPUTERNAME -Failback Immediate
```

Option 3 is complete.

> **Before the next node.** Re-run the storage-health gate from the top of Step 3 and
> wait until every virtual disk is Healthy/OK and `Get-StorageJob` is empty before
> remediating the next node. The resync that `Resume-ClusterNode` triggers must finish
> first; do not advance while it is still running.

#### Option 4: Stage the change, let a scheduled solution update activate it (no extra reboot)

Use this on ConnectX-6 (Lx and Dx), or any generation where a warm/OS reboot activates the
change (see NIC generation determines how the firmware change activates), when you have an
Azure Local solution update (platform or SBE) coming. You STAGE the firmware setting now and
let the update's own per-node reboots activate it, one reboot per node, with no separate
maintenance window. Do NOT use this on ConnectX-4 Lx: a warm reboot does not activate the
change there, so the update's reboots would leave it staged (use Option 1, Option 2, or a
cold power cycle instead).

This was validated in-house on a two-node ConnectX-6 (Lx + Dx) cluster: a normal solution
update (platform and SBE) activated the staged firmware-LLDP disable on every card on both
nodes as each node took its update reboot, and the setting persisted through the update's SBE
firmware flash. It is the lowest-disruption path when a maintenance window is already planned,
the change rides the reboots the update performs anyway.

The shared staging step above must have completed successfully on every Mellanox node. Do not reset or reboot a node when staging; the fabric remains unchanged until the scheduled update.

**1. Confirm the change is staged (not yet active).** Re-run the Diagnosis Step 6 query. The
next-boot column should show the disabled value (`OFF(0)` / `False(0)`) while the current
column still shows the old value, so the change is pending and the fabric is unchanged.

**2. Run the Azure Local solution update.** Start it the normal way, or let a scheduled update
run. Its Cluster-Aware Updating orchestration drains and reboots each node in turn, and that
per-node reboot activates the staged setting on that node. You do not run any extra reboot or
PCIe card reset.

**3. After the update completes, verify the change activated and persisted.** Re-run the
Diagnosis Step 6 query on every node: the current column should now show the disabled value on
every card. A firmware or NVM component in the update package can in principle reset the
setting to defaults, so this post-update re-check is mandatory. It was preserved in the
in-house ConnectX-6 validation, but confirm on your hardware.

> **Watch the update, not just the NIC.** Activating through a solution update means the update
> itself must succeed. The update's SBE (Solution Builder Extension) applicability scan queries
> each node's baseboard management controller (BMC, for example Dell iDRAC) over Redfish; a wedged
> controller can stall the update independently of this change (see
> [Known Limitations and Open Items](#known-limitations-and-open-items), "Activating via an Azure
> Local solution update can stall on a wedged BMC"). That is a controller issue, not a
> consequence of the firmware LLDP change.

#### Notes that apply to all four options

**Effect:** Removes the firmware LLDP agent's separate identity (the MAC-based
chassis-ID), collapsing each storage port to a single LLDP agent: the Windows
agent (hostname chassis-ID, bare LLDP with no DCBX TLVs). This removes the competing Mellanox LLDP identity. In this single-agent state a
Cisco NX-OS switch in auto mode reports `Detected: CIN`
with `Willing=No` (the switch does not report an IEEE peer on that port; see
Contributing Factors) and PFC auto-negotiation will not
converge. This is why Step 2 (forced PFC on the switch) is mandatory and is the
actual PFC fix; Step 3 resolves the dual-agent deadlock, not the auto-negotiation
fallback.

**Limitation:** This does not provide DCBX negotiation capability. The
switch must force PFC locally (Step 2).

**Persistence:** The `mlxconfig` change is written to NIC firmware (NVM) and
persists across reboots. It takes effect only after the NIC is reset: a live
`mlxfwreset` PCIe card reset on any validated generation, a warm/OS reboot on
ConnectX-6 (Lx and Dx), or a cold power cycle on ConnectX-4 Lx (a warm reboot does
not activate it there). See NIC generation determines how the firmware change
activates.

**NetworkATC interaction:** NetworkATC does not manage `mlxconfig` firmware
settings, so it will not revert this change. In-house validation on ConnectX-6 found
that an Azure Local solution (SBE) update preserved the disabled firmware-LLDP setting
across the update (it was not reset to default). A NIC firmware or NVM update can in
principle reset it, so re-check the firmware LLDP state after any firmware update
(Diagnosis Step 6).

**What you lose:** Disabling the firmware LLDP agent removes the host's only
DCBX speaker (the firmware-supplied IEEE DCBX). The switch will no longer
receive DCBX PFC or ETS configuration from the host via LLDP. This is why
Step 2 (forced PFC on the switch) is required alongside this step: the switch
must enforce PFC locally because DCBX negotiation is no longer available.

### Why All Three Steps Are Required (on a Mellanox cluster)

The three steps are not alternatives; together they form one remediation and
provide defense in depth:

- Step 1 keeps a single, durable host LLDP identity across reboots.
- Step 2 pins PFC statically on the switch so it never depends on DCBX negotiation,
  and keeps PFC active even if Step 3 is later reverted by an OS update, NIC
  firmware update, or configuration drift.
- Step 3 disables the Mellanox firmware LLDP agent, collapsing each storage port to
    a single LLDP identity.

All three steps are independently reversible. Step 1 and Step 2 are control-plane
changes that carry no link disruption; the MEDIUM risk for the overall procedure
comes from Step 3, whose firmware reset drops the link on the card being reset.
Whether the node must be drained first depends on the card-level redundancy verdict:
a REDUNDANT topology can take a live reset without draining (Option 1), while a
NOT-REDUNDANT (single-card plane) topology must be drained first (Option 2 or 3).
See Step 3 for the topology check and options.


## Verification After Remediation

The host-side checks below run cluster-wide from one node: they fan out to every
node with `Invoke-Command` and return a single distilled table, so you do not log
in to each node separately. The switch-side checks are per switch port and are run
on the switch.

### Host Side

```powershell
$nodes = (Get-ClusterNode).Name
$verify = Invoke-Command -ComputerName $nodes -ScriptBlock {
    function Get-Val($lines, $key) {
        $m = $lines | Select-String "$key\s+(\S+)" | Select-Object -First 1
        if ($m) { $m.Matches[0].Groups[1].Value } else { '' }
    }

    # Scope to the NetworkATC fabric uplinks (excludes the iDRAC/BMC USB NIC).
    $atc = @((Get-NetIntent).NetAdapterNamesAsList) |
        ForEach-Object { $_ -split '\s*,\s*' } | Where-Object { $_ } | Sort-Object -Unique
    $fabricNics = @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.Status -eq 'Up' -and $atc -contains $_.Name })

    $rows = @()

    foreach ($nic in $fabricNics) {
        # Windows LLDP agent returns 3 Scope rows per NIC, all the same; take one.
        $agent = Get-NetLldpAgent -NetAdapterName $nic.Name -ErrorAction SilentlyContinue |
            Select-Object -First 1
        $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Windows LLDP agent'
            Item = $nic.Name; State = if ($agent) { "$($agent.Status)" } else { '(not present)' }; Expected = 'Enabled' }

        $dcbx = Get-NetQosDcbxSetting -InterfaceAlias $nic.Name -ErrorAction SilentlyContinue
        $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Host DCBX Willing'
            Item = $nic.Name; State = if ($dcbx) { "$($dcbx.Willing)" } else { '(n/a)' }; Expected = 'False' }

        $rdma = Get-NetAdapterRdma -Name $nic.Name -ErrorAction SilentlyContinue
        $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'RDMA enabled'
            Item = $nic.Name; State = if ($rdma) { "$($rdma.Enabled)" } else { '(n/a)' }; Expected = 'True' }
    }

    # Host PFC on priority 3 (node-level).
    $pfc = Get-NetQosFlowControl -Priority 3 -ErrorAction SilentlyContinue
    $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Host PFC priority 3'
        Item = 'Priority 3'; State = if ($pfc) { "$($pfc.Enabled)" } else { '(n/a)' }; Expected = 'True' }

    # Mellanox firmware LLDP/DCBX (requires WinMFT). An out-of-scope host emits
    # one explicit n/a row instead of going silent.
    $mstDir = 'C:\Program Files\Mellanox\WinMFT'
    $nonMlx = @(Get-NetAdapter -Physical -ErrorAction SilentlyContinue |
        Where-Object { $_.InterfaceDescription -notmatch 'Mellanox|ConnectX|NVIDIA|Remote NDIS|USB' } |
        ForEach-Object { $_.InterfaceDescription -replace '\s*#\d+\s*$', '' } | Sort-Object -Unique)
    if (-not (Test-Path (Join-Path $mstDir 'mst.exe'))) {
        $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Mellanox FW LLDP/DCBX'
            Item = 'WinMFT not installed; not host-readable (use switch-side check)'; State = 'n/a'; Expected = 'n/a' }
    } else {
        Push-Location $mstDir
        try {
            $devices = @((& .\mst.exe status 2>&1) |
                Select-String 'mt\d+_pciconf\d+' -AllMatches |
                ForEach-Object { $_.Matches.Value } | Sort-Object -Unique)
            if (-not $devices) {
                $what = if ($nonMlx) { "No Mellanox NICs ($($nonMlx -join ', '))" } else { 'No Mellanox NICs' }
                $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Mellanox FW LLDP/DCBX'
                    Item = "$what; not host-readable (use switch-side check)"; State = 'n/a'; Expected = 'n/a' }
            }
            foreach ($dev in $devices) {
                $q = (& .\mlxconfig.exe -d $dev query 2>&1)
                foreach ($p in 'P1', 'P2') {
                    $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Mellanox FW LLDP TX'
                        Item = "$dev $p"; State = (Get-Val $q "LLDP_NB_TX_MODE_$p"); Expected = 'OFF(0)' }
                    $rows += [pscustomobject]@{ Node = $env:COMPUTERNAME; Check = 'Mellanox FW DCBX'
                        Item = "$dev $p"; State = (Get-Val $q "LLDP_NB_DCBX_$p"); Expected = 'False(0)' }
                }
            }
        }
        finally { Pop-Location }
    }

    $rows
} | Select-Object Node, Check, Item, State, Expected,
        @{ Name = 'OK'; Expression = { if ($_.Expected -eq 'n/a') { 'n/a' } elseif ($_.State -eq $_.Expected) { 'PASS' } else { 'FAIL' } } }

$verify | Sort-Object Node, Check, Item | Format-Table -AutoSize
```

Every row should read `PASS`. Any `FAIL` row names the node, the check, and the
item (NIC, or Mellanox device and port) that still needs attention. The expected
end state is the Windows LLDP agent `Enabled` on every fabric NIC, host DCBX
`Willing = False`, RDMA `True`, host PFC on priority 3 `True`, and every Mellanox
port reporting firmware LLDP TX `OFF(0)` and firmware DCBX `False(0)`.

Because the check covers every ATC fabric NIC, a management or compute port that
still reports `Willing = True` appears as a `FAIL` even though it does not affect
storage PFC; set those ports to `Willing = False` to retain the documented local posture.

Sample (abbreviated; both nodes remediated, additional NIC and device rows
omitted):

```
Node           Check               Item               State    Expected OK
----           -----               ----               -----    -------- --
ContosoNode-01 Host DCBX Willing   ethernet 3         False    False    PASS
ContosoNode-01 Host PFC priority 3 Priority 3         True     True     PASS
ContosoNode-01 Mellanox FW DCBX    mt4125_pciconf0 P1 False(0) False(0) PASS
ContosoNode-01 Mellanox FW LLDP TX mt4125_pciconf0 P1 OFF(0)   OFF(0)   PASS
ContosoNode-01 RDMA enabled        ethernet 3         True     True     PASS
ContosoNode-01 Windows LLDP agent  ethernet 3         Enabled  Enabled  PASS
ContosoNode-02 Host PFC priority 3 Priority 3         True     True     PASS
ContosoNode-02 Mellanox FW LLDP TX mt4127_pciconf0 P2 OFF(0)   OFF(0)   PASS
ContosoNode-02 Windows LLDP agent  ethernet 4         Enabled  Enabled  PASS
```

### Switch Side

> **Which ports?** Verify the **storage ports** from your port map (Mapping NIC
> Roles to Switch Ports, Step C); these must show PFC Oper On. If you also set
> mgmt/compute ports OFF, spot-check one of those "Mgmt/Compute" rows to confirm
> PFC is off there.

**Cisco NX-OS:**
```
show lldp neighbors interface ethernet 1/<port>
show interface priority-flow-control | include Ethernet1/<port>
```
Expected: exactly one LLDP neighbor per port (your host's hostname), PFC Mode On / Oper On. See the neighbor-count note below.

> **Reading the neighbor count.** Exactly one
> LLDP neighbor per storage port, your host's hostname, confirms the firmware LLDP
> agent is silent and the Windows agent is the sole speaker. Two neighbors on a port
> (your hostname plus a NIC MAC address as a second chassis-ID) mean a firmware LLDP
> agent is still transmitting. On a Mellanox node, stop and repeat Step 3 for the affected
> card. On a non-Mellanox node, a second chassis-ID means the NIC has its own firmware
> LLDP agent; Step 3 does not cover it, so use the NIC vendor's tooling to disable that
> agent, or keep forced PFC (Step 2) in place, which keeps PFC on regardless.

## Prevention

1. **Include forced PFC in Cisco NX-OS deployment templates.** Use `priority-flow-control mode on` on storage-facing ports rather than DCBX-negotiated PFC. Add the optional `send-tlv` keyword only if your baseline advertises the PFC TLV over LLDP. Keep the complete policy aligned with the [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md).

2. **Monitor for FW LLDP re-enablement.** NIC firmware updates or SBE
   updates may re-enable the Mellanox FW LLDP agent. Include a periodic
   check in maintenance runbooks.

3. **Run periodic verification** across the cluster after maintenance windows,
   firmware updates, or SBE updates to catch LLDP/DCBX configuration drift. The
   cluster-wide host check is in the Verification After Remediation section above.

4. **Confirm the Windows LLDP agent survives reboot.** After any planned node
   reboot, verify `Get-NetLldpAgent` still reports `AdminStatus = Enabled` on
   the storage NICs. If it reverts to `Disabled`, apply the Resolution Step 1 toggle in
   the Resolution section. The platform fix only
   benefits clusters newly deployed on Azure Local 12.2607 or later; clusters
   deployed on an earlier build still need the toggle even after updating to
   12.2607 or later.

## Known Limitations and Open Items

**The reason for the Cisco `CIN` display is not established.** The confirmed and actionable evidence is that Cisco NX-OS 10.3(4a) PFC auto mode did not converge in the validated single-agent state, while forced PFC remained operational. Direction-split capture found no CIN-subtype TLV on the wire. This guide therefore does not infer a Cisco state-machine mechanism from the display value. See [Appendix A](#appendix-a-test-evidence-matrix) for packet direction, OUI/subtype decoding, and CONFIRMED versus INFERRED boundaries.

**The Windows LLDP agent transmits no DCBX TLVs in the validated state.** The local `Willing = False` setting does not contradict this observation and is not evidence of DCBX advertisement. The [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md) defines the baseline relationship between static PFC/ETS and DCBX telemetry.

**The firmware-supplied IEEE DCBX injection point is not localized.** In states
C1/C2 the firmware-supplied IEEE DCBX originates below the host packet-capture
tap, so the captures confirm the switch-side effect but do not localize where on
the host the firmware generates the frames. This does not affect the remediation.

**Firmware-LLDP activation is validated across ConnectX-4 Lx, ConnectX-5 Ex, ConnectX-6
(Lx and Dx), and ConnectX-7.** The activation matrix in Step 3 (NIC generation determines
how the firmware change activates) reflects in-house testing on all four generations. Only
ConnectX-4 Lx requires a cold power cycle on the reboot path; ConnectX-5 Ex, ConnectX-6, and
ConnectX-7 activate on a warm reboot, and every generation activates via the
`mlxfwreset -l3` PCIe reset with no reboot.

**Activating via an Azure Local solution update can stall on a wedged BMC (Dell
iDRAC).** When you let a rolling Azure Local solution (SBE) update reboot the nodes to
activate the firmware change (Option 4), the update's SBE applicability scan queries each
node's local BMC over Redfish. In-house validation hit a case where one node's Dell iDRAC
returned HTTP 500 on its Thermal endpoint while the iDRAC overall health was OK, and the
update failed at roughly 47 percent, during the pre-apply scan, before any node was drained
or any firmware was flashed. This is a single-node BMC fault, not a result of the LLDP or
firmware change. Because it fails in the scan phase, nothing was applied, so nothing
reverts: the SBE stays at the prior version until a fixed retry moves it forward. To
recover: confirm the failing step is the SBE scan and the BMC is returning 500 (not a
genuine firmware failure); find the node whose iDRAC Thermal endpoint returns 500 while its
peers return 200; reset only that iDRAC (a BMC-only Manager.Reset, which does not touch the
host OS or the cluster node); wait for the endpoint to return 200; then retry the update.
The platform's own scan auto-retry does not clear a wedged iDRAC, so the BMC reset is the
actual fix.

**Aruba CX behavior and PFC syntax are not lab-validated in this guide.** The
`multiple_peers` deadlock is inferred from a production deployment, and the AOS-CX
`flow-control priority rxtx 3` syntax comes from the AOS-CX CLI documentation. Neither was
applied on Aruba hardware in the in-house lab. Confirm command availability on your AOS-CX
release before use.

## References

- [Physical network requirements for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/plan/physical-network-requirements)
- [Data Center Bridging (DCB)](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dcb/dcb-top)
- [Priority-based Flow Control (PFC)](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dcb/dcb-top#pfc)
- [Set-NetQosDcbxSetting](https://learn.microsoft.com/en-us/powershell/module/dcbqos/set-netqosdcbxsetting)
- [NVIDIA Mellanox Firmware Tools (WinMFT)](https://network.nvidia.com/products/adapter-software/firmware-tools/)
- [Azure Local QoS Policy](./Reference-TOR-QOS-Policy-Configuration.md)
- [Explicit Congestion Notification](./Reference-TOR-Explicit-Congestion-Notification.md)

## Appendix A: Test Evidence Matrix

The following tests were executed on two in-house clusters (7-node Mellanox
ConnectX-6 Lx and 3-node Intel E810) with Cisco NX-OS 10.3(4a) Top-of-Rack
(ToR) switches. Host DCBX on egress was measured with direction-split host
`pktmon` captures (host TX separated from switch RX by source MAC, OUI-decoded
on-box); the "Cisco DCBX detected" column is the DCBX state the switch
reported. Rows A1/A2/C1/C2 are lab tests on those clusters; row B1 reflects the
production dual-agent state and was not lab-reproduced.

| Test | Win LLDP | FW LLDP | Host DCBX on egress (pktmon TX) | Cisco DCBX detected | PFC (mode on) | PFC (auto) |
|---|---|---|---|---|---|---|
| B1 (production) | Enabled | Enabled (TX) | firmware IEEE [INFERRED] | CIN | On | not tested |
| A1 (baseline) | Enabled | Disabled | none, bare 802.3 [CONFIRMED] | CIN (see note) | On | Off |
| A2 (asserter) | Enabled | Disabled | none, bare 802.3 [CONFIRMED] | CIN (see note) | On | Off |
| C1 (FW only, Willing=True) | Disabled | Enabled (DCBX) | IEEE 802.1 [INFERRED: FW-generated, below host tap] | IEEE 802.1 | On | On |
| C2 (FW only, Willing=False) | Disabled | Enabled (DCBX) | IEEE 802.1 [INFERRED] | IEEE 802.1 | On | On |

The "Cisco DCBX detected" column is the DCBX state the switch reported. In
states A1/A2 the host NDIS-layer egress is bare (CONFIRMED) and the switch
reports `CIN`; in states C1/C2 the firmware supplies IEEE DCBX and the switch
reports `IEEE 802.1`. The `Detected:` reading tracks the port's PFC
configuration in the per-port contrast, but the precise reason for the `CIN`
reading is not established (not confirmed against a Cisco primary document, and
no CIN-subtype TLV appears on the wire to decode). See
Contributing Factors and Known Limitations.

Key conclusions from the matrix:
- Forced PFC (`mode on`) made PFC converge in every state tested in this matrix;
  no tested state failed with forced PFC. The matrix covers Cisco NX-OS 10.3(4a);
  the production dual-agent auto state (B1) was not lab-reproduced.
- On the same Mellanox host, a Cisco port in PFC auto detected `CIN` while a
  port in forced PFC (`mode on`) detected `IEEE 802.1` and PFC stayed up
  (CONFIRMED). This per-port contrast is the practical basis for mandating
  forced PFC.
- Auto PFC converges only when the firmware LLDP agent is the active DCBX
  speaker and the switch detects IEEE 802.1 (states C1/C2).
- With the Windows agent active and the firmware agent disabled (states A1/A2),
  host NDIS-layer egress is bare LLDP and the switch reports `CIN`; auto PFC
  does not converge. The host NDIS capture is identical on Mellanox and Intel.
- In the states where Willing was varied (C1/C2), the Willing flag (True vs False)
  had no observed effect on PFC convergence; Willing was not varied in the other
  tested states.
- The firmware LLDP agent alone (C1, C2) produces IEEE detection and working
  auto PFC, but this configuration loses the Windows LLDP identity and is not
  recommended for production.
- The switch detected `IEEE 802.1` only when the firmware agent was the sole LLDP
  speaker (Windows agent disabled, C1/C2). In both observed states where the Windows
  agent was active, the production dual-agent state (B1) and the remediated
  single-agent state (A1/A2), the switch detected `CIN`. Disabling the firmware
  agent alone did not change the auto-mode reading, so forced PFC at the switch,
  not a firmware change, is the PFC fix.

Direction-split wire evidence (host `pktmon` full-frame captures, TX separated
from RX by source MAC and OUI/subtype-decoded):
- Mellanox node, A1 state (Windows agent on, firmware agent off): host TX
  carried IEEE 802.3 TLVs only, with no IEEE 802.1 (`00:80:C2`) and no Intel
  (`00:1B:21`) DCBX TLVs (CONFIRMED). The IEEE 802.1 + CEE DCBX TLVs observed
  near the host were inbound (switch RX), not host egress.
- Byte-level decode of the switch's inbound advertisement: every Intel
  `00:1B:21` DCBX TLV on the wire originated from the Cisco switch ports and
  decodes as `DCBx Protocol: 1.01 CEE` (subtype `0x02`), carried alongside the
  switch's IEEE 802.1Qaz (`00:80:C2`) DCBX TLVs. No host frame carried a
  `00:1B:21` TLV, and no CIN (`0x01`) TLV appeared on the wire from any device
  (CONFIRMED). The switch's LLDP System Description TLV in the same capture
  self-identifies as Cisco Nexus NX-OS 10.3(4a), matching the tested platform.
- Intel node (Windows agent on), negative control: host TX carried IEEE 802.3
  only, with no DCBX TLVs (CONFIRMED), matching the Mellanox A1 result.
- No host-side OUI-level decode was captured for the firmware-only states
  (C1/C2); the firmware-supplied IEEE DCBX is inferred from the switch-side
  detection.

## Appendix B: Cisco NX-OS Command Reference

> For any command below that takes a `<port>`, substitute the specific switch
> ports from the port map you built in "Mapping NIC Roles to Switch Ports"
> (Step C): the "Storage" rows for storage-port checks, the "Mgmt/Compute" rows
> when verifying those ports.

### Cisco NX-OS
```
show lldp neighbors detail
show lldp dcbx interface ethernet 1/<port>
show interface priority-flow-control
show queuing interface ethernet 1/<port>
show interface counters errors non-zero
show logging last 200
```

## Appendix C: Acronym Quick Reference

| Acronym | Full Name | One-Sentence Definition |
|---|---|---|
| **ATC** | Network Adapter Traffic Control | Azure Local's automated host networking configuration engine; manages QoS, VLAN, and RDMA settings on storage NICs. It does not manage the Windows LLDP agent, whose lifecycle is owned by the OS and which is enabled by the pre-deployment Environment Validator. |
| **CEE** | Converged Enhanced Ethernet | A pre-standard DCBX dialect developed by Intel as a stepping stone toward IEEE 802.1Qaz. It shares Intel's OUI `00:1B:21` with CIN and is distinguished by TLV subtype `0x02` (CIN is subtype `0x01`). |
| **CIN** | Cisco Intel Nuova | The earliest pre-standard DCBX dialect (2008), co-developed by Cisco, Intel, and Nuova Systems. It rides Intel's OUI `00:1B:21` (subtype `0x01`), the same OUI as CEE; Cisco NX-OS uses "CIN" as its internal label when it detects pre-standard DCBX framing. |
| **CoS** | Class of Service | An 802.1p priority tag (0 through 7) carried in the VLAN header that identifies the traffic class a frame belongs to. |
| **CSV** | Cluster Shared Volume | A shared filesystem layer that allows multiple cluster nodes to read and write the same NTFS or ReFS volume simultaneously. |
| **DCB** | Data Center Bridging | A collection of IEEE standards (PFC, ETS, DCBX) that enable lossless Ethernet for storage traffic. |
| **DCBX** | Data Center Bridging Exchange | An LLDP-based protocol that allows a host and switch to negotiate PFC, ETS, and application priority settings automatically. |
| **ETS** | Enhanced Transmission Selection | IEEE 802.1Qaz feature that allocates bandwidth percentages to traffic classes (e.g., 50% for RDMA, 1% for cluster heartbeat). |
| **FW** | Firmware | In this document, refers to Mellanox ConnectX onboard firmware, which runs independently of the OS. |
| **IEEE** | Institute of Electrical and Electronics Engineers | The standards body that ratified 802.1Qaz (ETS), 802.1Qbb (PFC), and 802.1AB (LLDP). |
| **iWARP** | Internet Wide Area RDMA Protocol | An RDMA transport that runs over TCP; does not require PFC or ETS because TCP handles retransmission. |
| **LLDP** | Link Layer Discovery Protocol | IEEE 802.1AB protocol used by network devices to advertise their identity and capabilities to directly connected neighbors. |
| **NIC** | Network Interface Card | The physical network adapter in the server. |
| **NVM** | Non-Volatile Memory | Persistent storage on the NIC that holds firmware configuration parameters (e.g., `mlxconfig` settings). |
| **OUI** | Organizationally Unique Identifier | A 3-byte prefix in LLDP TLVs that identifies which organization defined the TLV (e.g., `00:80:C2` = IEEE 802.1, `00:1B:21` = Intel). Both CIN and CEE ride Intel's `00:1B:21` and are distinguished by TLV subtype (CIN `0x01`, CEE `0x02`); CIN has no separate OUI. |
| **PFC** | Priority Flow Control | IEEE 802.1Qbb feature that sends pause frames for specific CoS priorities, preventing packet drops on lossless traffic classes. |
| **RDMA** | Remote Direct Memory Access | A technology that allows one server to read from or write to another server's memory without involving either server's CPU. |
| **RoCE** | RDMA over Converged Ethernet | Version 1 runs over Ethernet (layer 2); version 2 (RoCEv2) runs over UDP and requires PFC for lossless delivery. |
| **S2D** | Storage Spaces Direct | The software-defined storage subsystem in Azure Local that pools local disks across cluster nodes into shared volumes. |
| **SMB** | Server Message Block | The file-sharing protocol used by Azure Local for storage traffic; SMB Direct enables RDMA acceleration. |
| **TLV** | Type-Length-Value | The encoding format for data elements within an LLDP frame; each TLV carries one piece of information (e.g., chassis ID, PFC config). |
| **ToR** | Top-of-Rack | The network switch physically located at the top of the server rack, connecting all servers in that rack to the network. |
