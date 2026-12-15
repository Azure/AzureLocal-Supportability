<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "command",
    "signal": "Step 1 prints ARB_VM_NO_IPV4: the Arc resource bridge VM's cluster role is Online and the VM is Running, but Hyper-V reports no IPv4 address on its network adapter, and the adapter's MAC address matches MOC"
  }
}
-->

# Arc resource bridge is Offline while its VM is Running with no IPv4 address

## Table of contents

- [Revision history](#revision-history)
- [At a glance](#at-a-glance)
- [Symptoms](#symptoms)
- [Is this the right article?](#is-this-the-right-article)
- [Cause](#cause)
- [Terms used in this article](#terms-used-in-this-article)
- [Before you start](#before-you-start)
- [Issue Validation](#issue-validation)
- [Mitigation Details](#mitigation-details)
- [Verify the fix](#verify-the-fix)
- [Rollback](#rollback)
- [When to contact Microsoft Support](#when-to-contact-microsoft-support)
- [Related documentation](#related-documentation)

## Revision history

| Date | Summary |
| --- | --- |
| 2026-12-14 | First version. |

## At a glance

| | |
| --- | --- |
| What happens | The Arc resource bridge (ARB) shows **Offline** in Azure. On the cluster, the ARB VM's cluster role is **Online** and the VM is **Running**, but its network adapter has no IPv4 address (only an IPv6 link-local address, or nothing). This usually follows a power loss or an unexpected shutdown. |
| Applies to | Azure Local, version 23H2 and later, where the Arc resource bridge runs as a VM on the cluster. |
| Severity | High for management. While the bridge is offline you can't create, change, or delete Azure Local VMs or AKS Arc clusters from Azure. VMs and AKS clusters that are already running keep running. |
| Who should act | An administrator with local administrator rights on the cluster machines, plus the person who can approve a short outage of Azure Local VM and AKS management. |
| Time to fix | 10 to 20 minutes, including about 5 to 10 minutes while the ARB VM restarts. |
| Fix | Shut down the ARB VM's guest operating system with `Stop-VM`, then start the VM again. **Don't** use `Stop-ClusterGroup`: for this role it saves and resumes the stuck VM instead of restarting it. |
| First step | Run [Step 1](#step-1-check-the-resource-bridge-vm). |

## Symptoms

- In the Azure portal, the Arc resource bridge resource shows **Status: Offline**. Azure Local VM and AKS Arc operations from Azure fail or time out. Azure shows `Offline` only about 20 minutes after the bridge stops answering, so for the first minutes it can still show `Running`.
- On the cluster, Failover Cluster Manager shows the ARB VM's role as **Running**, so nothing looks wrong there.
- `Get-VM | Get-VMNetworkAdapter` for the ARB VM shows no IPv4 address in `IPAddresses`, only an IPv6 link-local address, or an empty list. A healthy ARB VM shows two IPv4 addresses: the VM's own address and the Kubernetes API server address.
- `Get-HealthFault` lists the health fault `ARCVMStack.ARBStatusUnhealthy`, "Arc Resource Bridge is offline. Auto-remediation will be attempted. If the issue persists, contact Microsoft Support." Windows Admin Center shows it as a cluster alert. Azure Local raises it only when its scheduled resource bridge health check runs, which can be hours after the bridge went offline. Its automatic fix only starts a cluster role that isn't Online, so it doesn't fix this problem.
- In Hyper-V Manager, the VM's console doesn't show a login prompt for a running system. It can show an **Emergency Mode** prompt, a list of services that failed to start, or the Hyper-V **Virtual Machine Boot Summary** with "No operating system was loaded".
- It typically starts after a power loss, an unexpected shutdown, or storage that was briefly unavailable while the VM was starting.

In MOC, the ARB VM is named with a long hexadecimal string followed by `-control-plane-` and a number, or by `-control-plan` and five random characters. In Hyper-V and the cluster, the VM and its role carry that name plus a short suffix, for example `<45 hex characters>-control-plane-0-<8 hex characters>` or `<45 hex characters>-control-plan<5 random characters>-<8 hex characters>`.

## Is this the right article?

Several problems make the resource bridge show **Offline**. [Step 1](#step-1-check-the-resource-bridge-vm) tells them apart. Use this table to see why each one needs a different fix.

| What you see | Which problem it is | Where to go |
| --- | --- | --- |
| The ARB VM's cluster role is **Offline** or **Failed** (often during a solution update) | The role itself is down | [Update fails with ARB offline](../Update/Update-fails-with-ARB-offline.md). Step 1 prints `ARB_ROLE_NOT_ONLINE`. |
| The role is **Online**, the VM is **Running**, no IPv4 address, MAC address matches MOC | **This article** | Step 1 prints `ARB_VM_NO_IPV4`. |
| The role is **Online**, the VM is **Running**, no IPv4 address, MAC address doesn't match MOC | The VM's network adapter MAC address was changed, so the guest can't find the adapter it configures | Don't restart. Contact Microsoft Support. Step 1 prints `ARB_VM_MAC_MISMATCH`. |
| MOC doesn't answer, or its known-issue check reports a health problem | MOC (Microsoft on-premises cloud) is unhealthy | Fix MOC first. Step 1 prints `MOC_UNHEALTHY`, or Step 2 prints `MOC_CHECK_FAILED`. |
| The VM has IPv4 addresses | The VM is reachable; the cause is elsewhere (for example the outbound connection to Azure) | Not this article. Step 1 prints `ARB_VM_HAS_IPV4`. |

## Cause

The ARB VM's guest operating system (Azure Linux) assigns its IPv4 addresses itself, from a static configuration, late in its startup. If the guest stops partway through starting, for example in Emergency Mode after a power loss or because its disk was briefly unavailable, it never assigns those addresses and the Kubernetes services in the bridge don't start. The VM keeps running, so Hyper-V and the cluster report it as healthy, while Azure loses contact with the bridge.

Shutting down the guest and starting the VM again lets it start cleanly. Restarting the cluster role doesn't do that: the ARB VM's cluster resource has its offline action set to **Save** (`OfflineAction` = 1), so `Stop-ClusterGroup` saves the VM's memory and `Start-ClusterGroup` resumes it in the same stuck state.

## Terms used in this article

| Term | Meaning |
| --- | --- |
| Arc resource bridge (ARB) | The Kubernetes-based appliance that lets Azure manage Azure Local VMs and AKS Arc clusters on the cluster. It runs as one VM, the ARB VM. |
| MOC | Microsoft on-premises cloud, the cluster service that creates and tracks the ARB VM and its network adapter. |
| Cluster role | The failover cluster object (a group) that runs the ARB VM. Its state is **Online** while the VM runs. |
| Emergency Mode | A Linux startup state in which the system stops before its services and network start, and waits at a console prompt. |
| `Support.AksArc` | A Microsoft PowerShell module on the PowerShell Gallery that checks for known MOC, ARB, and AKS Arc problems. |

## Before you start

- Run every block in an elevated Windows PowerShell 5.1 session on a machine in the cluster. Paste or run each block as a whole.
- Step 1 can run on any machine. Steps 5 to 7 change the ARB VM, so they act only when run on the machine that owns its cluster role; on another machine they print `ARB_VM_ON_ANOTHER_MACHINE` with the owner's name and change nothing.
- Don't start this procedure while a solution update or an ARB update is running. Stopping the ARB VM during an update can break the update and the bridge. Step 1 checks for a running solution update.
- The restart makes Azure Local VM and AKS Arc management from Azure unavailable for about 5 to 10 minutes. Running VMs and AKS clusters keep running.

## Issue Validation

### Step 1: Check the resource bridge VM

This read-only check finds the ARB VM through MOC, and prints the facts that separate this problem from the look-alikes in [Is this the right article?](#is-this-the-right-article): whether an update is running, the cluster role's state, the VM's state, its IPv4 addresses, and its MAC address next to the one MOC recorded. It changes nothing.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    try {
        $active = @(Get-SolutionUpdate | Where-Object { "$($_.State)" -match '^(Downloading|Preparing|HealthChecking|Installing)' })
    }
    catch {
        Write-Output "ARB_STATE_UNAVAILABLE: Get-SolutionUpdate failed: $($_.Exception.Message)"
        return
    }
    if ($active.Count -gt 0) {
        Write-Output "ARB_UPDATE_IN_PROGRESS: $(($active | ForEach-Object { "$($_.DisplayName) ($($_.State))" }) -join '; ')"
        return
    }
    try {
        $mocVm = @(Get-MocVirtualMachine -Group management)
        $mocNic = @(Get-MocNetworkInterface -Group management)
    }
    catch {
        Write-Output "MOC_UNHEALTHY: MOC did not answer: $($_.Exception.Message)"
        return
    }
    if ($mocVm.Count -ne 1) {
        Write-Output "ARB_STATE_UNAVAILABLE: expected one resource bridge VM in the MOC group 'management', found $($mocVm.Count)."
        return
    }
    $vmName = "$($mocVm[0].name)"
    $roles = @(Get-ClusterGroup | Where-Object { $_.GroupType -eq 'VirtualMachine' -and $_.Name -like "$vmName*" })
    if ($roles.Count -ne 1) {
        Write-Output "ARB_STATE_UNAVAILABLE: expected one cluster role named $vmName*, found $($roles.Count)."
        return
    }
    $role = $roles[0]
    $owner = "$($role.OwnerNode)"
    if ("$($role.State)" -ne 'Online') {
        Write-Output "ARB_ROLE_NOT_ONLINE: the role $($role.Name) is $($role.State) on $owner."
        return
    }
    try {
        $vm = Get-VM -Name $role.Name -ComputerName $owner
        $adapters = @($vm | Get-VMNetworkAdapter)
    }
    catch {
        if ($owner -ne $env:COMPUTERNAME) {
            Write-Output "ARB_VM_ON_ANOTHER_MACHINE: the VM runs on $owner and could not be read from here. Run this check on $owner."
        }
        else {
            Write-Output "ARB_STATE_UNAVAILABLE: could not read the VM: $($_.Exception.Message)"
        }
        return
    }
    $ipv4 = @($adapters | ForEach-Object { $_.IPAddresses } | Where-Object { $_ -match '^\d{1,3}(\.\d{1,3}){3}$' -and $_ -notlike '169.254.*' })
    $vmMac = (@($adapters | ForEach-Object { "$($_.MacAddress)" }) -join ',').ToUpperInvariant()
    $mocMac = (@($mocNic | Where-Object { "$($_.name)" -like "$vmName*" } | ForEach-Object { "$($_.properties.macAddress)" -replace '[:-]', '' }) -join ',').ToUpperInvariant()
    $shown = 'none'
    if ($ipv4.Count -gt 0) { $shown = $ipv4 -join ', ' }
    Write-Output "Role $($role.Name) is Online on $owner. VM state: $($vm.State). IPv4 addresses: $shown. VM MAC: $vmMac. MOC MAC: $mocMac."
    if ("$($vm.State)" -ne 'Running') {
        Write-Output "ARB_VM_NOT_RUNNING: the VM is $($vm.State)."
        return
    }
    if ($ipv4.Count -gt 0) {
        Write-Output 'ARB_VM_HAS_IPV4'
        return
    }
    if (-not $mocMac -or $vmMac -ne $mocMac) {
        Write-Output 'ARB_VM_MAC_MISMATCH'
        return
    }
    Write-Output 'ARB_VM_NO_IPV4'
}
```

Example output for this problem:

```output
Role <vm name> is Online on <node name>. VM state: Running. IPv4 addresses: none. VM MAC: 02EC00000000. MOC MAC: 02EC00000000.
ARB_VM_NO_IPV4
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_VM_NO_IPV4` | The role is Online, the VM is Running, it has no IPv4 address, and its MAC address matches MOC. This is the problem this article fixes. | Go to [Step 2](#step-2-check-moc-with-supportaksarc). |
| `ARB_VM_MAC_MISMATCH` | The VM's MAC address doesn't match the one MOC recorded. A restart won't help. | Don't restart. Go to [If Step 1 prints ARB_VM_MAC_MISMATCH](#if-step-1-prints-arb_vm_mac_mismatch). |
| `ARB_UPDATE_IN_PROGRESS` | A solution update is running. | Don't change the ARB VM. Wait for the update to finish or fail, then run Step 1 again. If the update failed with the ARB offline, see [Update fails with ARB offline](../Update/Update-fails-with-ARB-offline.md). |
| `ARB_ROLE_NOT_ONLINE` | The ARB VM's cluster role isn't Online. | Not this article. See [Update fails with ARB offline](../Update/Update-fails-with-ARB-offline.md), which covers a role that isn't Online. Its checks find the role only by a name that ends in `-control-plane-` and a number. If the role name Step 1 printed has the other form, `-control-plan` and five characters, those checks don't find the role; don't take that as a sign the role is Online, and contact Microsoft Support with the output of Step 1. |
| `ARB_VM_NOT_RUNNING` | The VM is Off, Saved, or Paused while its role is Online. | Not this article. Starting the role doesn't change a VM in this state, and the steps here don't apply. Contact Microsoft Support with the output of Step 1. |
| `ARB_VM_HAS_IPV4` | The VM has IPv4 addresses. | Not this article. If Azure still shows the bridge Offline, contact Microsoft Support. |
| `MOC_UNHEALTHY` | MOC didn't answer. | Go to [Step 2](#step-2-check-moc-with-supportaksarc) and fix MOC first. |
| `ARB_VM_ON_ANOTHER_MACHINE` | The VM couldn't be read from this machine. | Run Step 1 on the machine it names. |
| `ARB_STATE_UNAVAILABLE` | Something couldn't be read, or more than one ARB VM was found. | Fix the error it prints and run Step 1 once more. If it prints `ARB_STATE_UNAVAILABLE` again, contact Microsoft Support with the output. |

### Step 2: Check MOC with Support.AksArc

Before you restart the ARB VM, rule out an unhealthy MOC: if MOC is unhealthy, the restart doesn't help. This step installs the `Support.AksArc` module from the PowerShell Gallery if it isn't already installed, then runs its read-only known-issue checks. Run it on one machine in the cluster; the checks cover every machine.

**Changes:** installs the `Support.AksArc` PowerShell module for all users if it's missing. It doesn't change MOC, the ARB VM, or the cluster.

Run it in Windows PowerShell 5.1 (`powershell.exe`), signed in directly to the machine, not over a remote PowerShell session. The module also needs PowerShell remoting from this machine to every other machine that is Up; otherwise it stops without running its checks.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'
    if ($PSVersionTable.PSEdition -ne 'Desktop') {
        Write-Output 'MOC_CHECK_UNAVAILABLE: run this step in Windows PowerShell 5.1 (powershell.exe), not PowerShell 7.'
        return
    }
    try {
        if (-not (Get-Module -ListAvailable -Name Support.AksArc)) {
            Install-Module -Name Support.AksArc -Repository PSGallery -Force
        }
        Import-Module Support.AksArc -Force
    }
    catch {
        Write-Output "MOC_CHECK_UNAVAILABLE: Support.AksArc could not be installed or loaded: $($_.Exception.Message)"
        return
    }
    $ErrorActionPreference = 'Continue'
    try {
        $out = @(Test-SupportAksArcKnownIssues 2>&1)
    }
    catch {
        $out = @($_)
    }
    $errors = @($out | Where-Object { $_ -is [System.Management.Automation.ErrorRecord] })
    $results = @($out | Where-Object { $_ -isnot [System.Management.Automation.ErrorRecord] -and $null -ne $_ -and $null -ne $_.PSObject.Properties['TestName'] })
    foreach ($e in $errors) { Write-Output "Error: $($e.Exception.Message)" }
    $critical = @($errors | Where-Object { "$($_.Exception.Message)" -like '*Critical Test*' })
    $remote = @($errors | Where-Object { "$($_.Exception.Message)" -like '*not over remote powershell*' })
    if ($remote.Count -gt 0) {
        Write-Output 'MOC_CHECK_UNAVAILABLE: the module could not reach every machine over PowerShell remoting and ran no checks.'
        return
    }
    if ($critical.Count -gt 0) {
        Write-Output 'MOC_CHECK_FAILED: a critical MOC check failed, so the module stopped.'
        return
    }
    if ($results.Count -eq 0) {
        Write-Output 'MOC_CHECK_UNAVAILABLE: the module returned no check results.'
        return
    }
    $patchTests = 'Validate MOC is on Latest Patch Version', 'MOC Not on Latest Patch Version'
    $failed = @($results | Where-Object { "$($_.Status)" -in 'Failed', 'Error' -and "$($_.TestName)" -notin $patchTests })
    $notBlocking = @($results | Where-Object { ("$($_.Status)" -in 'Failed', 'Error' -and "$($_.TestName)" -in $patchTests) -or "$($_.Status)" -eq 'Warning' })
    foreach ($r in $notBlocking) { Write-Output "Not blocking: $($r.TestName) ($($r.Status)): $($r.Message)" }
    if ($failed.Count -gt 0) {
        foreach ($r in $failed) { Write-Output "Failed: $($r.TestName): $($r.Message)" }
        Write-Output "MOC_CHECK_FAILED: $($failed.Count) MOC check(s) failed."
        return
    }
    Write-Output "MOC_CHECK_PASSED: $($results.Count) checks ran; no MOC health check failed."
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `MOC_CHECK_PASSED` | No MOC health check failed. A line that starts with `Not blocking:` reports a newer MOC patch, a MOC patch check that couldn't run (for example, because the MOC release catalog couldn't be downloaded), or a `Warning` test to review; none of them makes MOC unhealthy or explains a missing IPv4 address. | Go to [Step 4](#step-4-approve-the-restart). |
| `MOC_CHECK_FAILED` | At least one MOC health check failed (each is listed on a `Failed:` line), or a critical check failed and the module stopped (shown on an `Error:` line). | Go to [Step 3](#step-3-fix-moc-only-if-step-2-printed-moc_check_failed). |
| `MOC_CHECK_UNAVAILABLE` | The checks didn't run: the module couldn't be installed (for example, the machines can't reach the PowerShell Gallery through a proxy, or the cluster is disconnected), the step ran in PowerShell 7, the module couldn't reach every machine over PowerShell remoting, or it returned no results. | If the message names PowerShell 7, open Windows PowerShell 5.1 and run Step 2 once more. If it names remoting and you ran Step 2 over a remote session, sign in directly to the machine and run Step 2 once more; if you were already signed in directly, fix PowerShell remoting to the machine named on an `Error:` line, or run Step 2b. Otherwise run [Step 2b](#step-2b-check-moc-by-hand-only-if-step-2-printed-moc_check_unavailable). |

The known-issue checks look at MOC, not at the ARB VM's network, so they pass while the ARB VM has no IPv4 address. Step 1 is the check for that.

### Step 2b: Check MOC by hand (only if Step 2 printed MOC_CHECK_UNAVAILABLE)

This read-only check covers the two MOC services the restart depends on: the MOC cloud agent cluster role must be Online, and the MOC node agent service `wssdagent` must be running. It checks the cloud agent once and `wssdagent` on the machine you run it on, so run it on every machine in the cluster.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    try {
        $agents = @(Get-ClusterGroup | Where-Object { $_.Name -like 'ca-*' })
        $node = Get-Service -Name wssdagent
    }
    catch {
        Write-Output "MOC_UNHEALTHY: the MOC services could not be read on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    $notOnline = @($agents | Where-Object { "$($_.State)" -ne 'Online' })
    if ($agents.Count -ne 1 -or $notOnline.Count -gt 0) {
        Write-Output "MOC_UNHEALTHY: expected one Online MOC cloud agent role (ca-*), found: $(($agents | ForEach-Object { "$($_.Name)=$($_.State)" }) -join ', ')"
        return
    }
    if ("$($node.Status)" -ne 'Running') {
        Write-Output "MOC_UNHEALTHY: wssdagent is $($node.Status) on $env:COMPUTERNAME."
        return
    }
    Write-Output "MOC_BASIC_CHECK_PASSED: cloud agent role $($agents[0].Name) is Online and wssdagent is Running on $env:COMPUTERNAME."
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `MOC_BASIC_CHECK_PASSED` | The MOC cloud agent role is Online and `wssdagent` runs on this machine. | When every machine prints it, go to [Step 4](#step-4-approve-the-restart). |
| `MOC_UNHEALTHY` | A MOC service isn't running. The module that fixes MOC (Step 3) can't be installed here. | Don't restart the ARB VM. Contact Microsoft Support with the output; see [When to contact Microsoft Support](#when-to-contact-microsoft-support). |

### Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | Step 1 prints the role `Online`, the VM `Running`, `IPv4 addresses: none`, matching MAC addresses, and `ARB_VM_NO_IPV4`. `Get-VMNetworkAdapter` for the ARB VM, run on the machine that owns its role, shows no IPv4 address in `IPAddresses`. After the scheduled resource bridge health check has run, `Get-HealthFault` lists the fault `ARCVMStack.ARBStatusUnhealthy`. |
| Azure portal | shown | **Azure Arc** > **Resource bridges** (or the cluster's resource group) > the cluster's Arc resource bridge resource shows **Status** `Offline`. Azure changes the status only after it stops hearing from the bridge, about 20 minutes after the VM lost its addresses, so a bridge that still shows `Running` doesn't rule this problem out; Step 1 checks the VM directly. |
| Windows event logs | not-evident | Scope checked: the machine that owns the ARB VM's role, while the VM had no IPv4 address, in the Hyper-V Worker, Hyper-V VMMS, FailoverClustering, Health-Hci, System, and Application logs. The host only records that the VM started and that its role is Online (for example Hyper-V-Worker Event ID 18601, "successfully booted an operating system", and Health-Hci Event ID 8710 with `CounterValue` 2, Online), because it doesn't see the guest's network configuration. |
| Cluster logs using Get-ClusterLog | not-evident | Scope checked: the cluster log of every machine, while the VM had no IPv4 address. It records the ARB VM's resources as Online only, because the cluster tracks the VM's power state, not the guest's network. |
| Windows Failover Cluster Manager | not-evident | Scope checked: **Roles** on every machine, while the VM had no IPv4 address. The ARB VM's role shows **Running** because the cluster tracks only the VM's power state, which stays Running. |
| Windows Admin Center (standalone host) | shown | Scope checked: the cluster's alerts, and the **Events** tool's System and Application logs on the machine that owns the role, while the VM had no IPv4 address. Once the scheduled resource bridge health check has run, the alerts show the health fault `ARCVMStack.ARBStatusUnhealthy`, "Arc Resource Bridge is offline." Before it runs there is no alert for the ARB VM, and the events only record the VM's network adapter connecting, because the host doesn't see the guest's IPv4 configuration. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | shown | From documented behavior, not observed live. Windows Admin Center in the Azure portal gives the same tools as Windows Admin Center on premises, including the cluster dashboard ([Manage Azure Local clusters using Windows Admin Center in Azure](https://learn.microsoft.com/windows-server/manage/windows-admin-center/azure/manage-hci-clusters)), and Windows Admin Center shows active cluster health faults as alerts on that dashboard ([Network HUD health faults and events](https://learn.microsoft.com/windows-server/networking/network-hud-overview#network-hud-health-faults-and-events)). So once the scheduled resource bridge health check has raised `ARCVMStack.ARBStatusUnhealthy`, the dashboard's alerts show that fault. Before the check runs, there is no alert for the ARB VM. |
| Component / tool log files (on disk) | not-evident | Scope checked: the MOC node agent log `C:\ProgramData\wssdagent\log\wssdagent.log` on every machine and the MOC cloud agent log `wssdcloudagent.log` under the `MocArb\WorkingDirectory\CloudStore\log` folder on the infrastructure volume, while the VM had no IPv4 address. The node agent log only records its routine cluster queries and change notifications for the ARB VM, with no error, and the cloud agent log has no entry for it, because MOC tracks the VM's power state, not the guest's network configuration. The bridge's own logs are inside the guest. |

## Mitigation Details

### Step 3: Fix MOC (only if Step 2 printed MOC_CHECK_FAILED)

This applies only when Step 2 printed `MOC_CHECK_FAILED`. If it printed `MOC_CHECK_PASSED`, go to [Step 4](#step-4-approve-the-restart).

**Operator action.** The cluster administrator, signed in directly to a machine in the cluster (its console or a Remote Desktop session) in Windows PowerShell 5.1, fixes the MOC checks that failed by following [Test for issues with remediation](../AKS/Support-aksarc-module.md#test-for-issues-with-remediation) in the Support.AksArc module article. Don't run `Invoke-SupportAksArcRemediation` on its own: run without a test name, it applies the fix for every check that didn't pass, and some fixes stop and remove VMs. That article checks that no solution update is running, keeps fixes that remove VMs behind the VM owner's approval, and describes what each fix changes. Its fixes can update MOC and restart MOC services, and they can't be undone. They don't restart the ARB VM. Done when that article's fix completes and the check below prints `MOC_FIXED`.

This read-only check runs the module's known-issue checks again on the same machine. It changes nothing.

```powershell
& {
    $before = $Error.Count
    try {
        $results = @(Test-SupportAksArcKnownIssues | Where-Object { $null -ne $_ -and $null -ne $_.PSObject.Properties['TestName'] })
    }
    catch {
        $results = @()
    }
    $new = $Error.Count - $before
    $errors = @(if ($new -gt 0) { $Error[0..($new - 1)] | Where-Object { "$($_.Exception.Message)" -like '*Critical Test*' -or "$($_.Exception.Message)" -like '*not over remote powershell*' } })
    $patchTests = 'Validate MOC is on Latest Patch Version', 'MOC Not on Latest Patch Version'
    $failed = @($results | Where-Object { "$($_.Status)" -in 'Failed', 'Error' -and "$($_.TestName)" -notin $patchTests })
    foreach ($e in $errors) { Write-Output "Error: $($e.Exception.Message)" }
    foreach ($r in $failed) { Write-Output "Failed: $($r.TestName): $($r.Message)" }
    if ($errors.Count -gt 0 -or $results.Count -eq 0 -or $failed.Count -gt 0) {
        Write-Output 'MOC_STILL_FAILED: a MOC check still fails, or the checks did not run.'
        return
    }
    Write-Output "MOC_FIXED: $($results.Count) checks ran; no MOC health check failed."
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `MOC_FIXED` | No MOC health check fails now. | Go back to [Step 1](#step-1-check-the-resource-bridge-vm). Continue with Step 4 only if Step 1 prints `ARB_VM_NO_IPV4`; if it prints `ARB_VM_HAS_IPV4`, fixing MOC was enough. |
| `MOC_STILL_FAILED` | A MOC check still fails, or the checks didn't run. | Don't restart the ARB VM. Contact Microsoft Support with the output; see [When to contact Microsoft Support](#when-to-contact-microsoft-support). |

### Step 4: Approve the restart

**Stop here and confirm.** The person who owns this cluster first confirms in the Azure portal that the Arc resource bridge resource of this cluster shows **Status** `Offline`. Step 1 reads the guest's addresses through Hyper-V, which reports none when the guest can't send them to the host, even if the bridge works ([Get-VMNetworkAdapter doesn't report IP addresses](https://learn.microsoft.com/troubleshoot/windows-server/virtualization/get-vmnetworkadapter-doesnt-report-ip-addresses)). Azure hears from the bridge itself, so `Offline` confirms the bridge is down. If it shows `Running`, don't restart: check again once 20 minutes have passed since Step 1 first printed `ARB_VM_NO_IPV4`, and if it still shows `Running`, the bridge works and this article doesn't apply. The owner then approves restarting the ARB VM now: Azure Local VM and AKS Arc management from Azure will be unavailable for about 5 to 10 minutes, no solution update or ARB update may be running, and none may be scheduled to start in the next hour. Then run the check below on the machine that owns the ARB VM's role (Step 1 names it). Done when the owner approved and the check prints `ARB_RESTART_READY`.

This read-only check confirms, right before the restart, that the problem is still present on this machine. It changes nothing.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    try {
        $updates = @(Get-SolutionUpdate)
        $active = @($updates | Where-Object { "$($_.State)" -match '^(Downloading|Preparing|HealthChecking|Installing)' })
        $schedules = @()
        if (Get-Command -Name Get-SolutionUpdateSchedule -ErrorAction SilentlyContinue) {
            $schedules = @(Get-SolutionUpdateSchedule | Where-Object { "$($_.State)" -in 'Pending', 'NotReady', 'Triggering' })
        }
        $mocVm = @(Get-MocVirtualMachine -Group management)
        $mocNic = @(Get-MocNetworkInterface -Group management)
        $groups = @(Get-ClusterGroup)
        $vms = @(Get-VM)
    }
    catch {
        Write-Output "ARB_RESTART_NOT_READY: the current state could not be read: $($_.Exception.Message)"
        return
    }
    if ($active.Count -gt 0 -or @($schedules | Where-Object { "$($_.State)" -eq 'Triggering' }).Count -gt 0) {
        Write-Output 'ARB_RESTART_NOT_READY: a solution update is running or starting.'
        return
    }
    if (@($updates | Where-Object { "$($_.State)" -eq 'ScheduledToInstall' }).Count -gt 0 -and $schedules.Count -eq 0) {
        Write-Output 'ARB_RESTART_NOT_READY: a solution update is scheduled to install, but its start time could not be read.'
        return
    }
    $limitTicks = [DateTime]::UtcNow.AddHours(1).Ticks
    foreach ($sch in $schedules) {
        $startUtc = [DateTime]$sch.StartTimeUtc
        if ($startUtc.Kind -eq 'Local') { $startUtc = $startUtc.ToUniversalTime() }
        if ($startUtc.Ticks -lt $limitTicks) {
            Write-Output "ARB_RESTART_NOT_READY: solution update $($sch.Target.UpdateName) is scheduled to start at $($startUtc.ToString('yyyy-MM-dd HH:mm', [Globalization.CultureInfo]::InvariantCulture)) UTC, within the next hour."
            return
        }
    }
    if ($mocVm.Count -ne 1) {
        Write-Output "ARB_RESTART_NOT_READY: expected one resource bridge VM in MOC, found $($mocVm.Count)."
        return
    }
    $vmName = "$($mocVm[0].name)"
    $roles = @($groups | Where-Object { $_.GroupType -eq 'VirtualMachine' -and $_.Name -like "$vmName*" })
    if ($roles.Count -ne 1) {
        Write-Output "ARB_RESTART_NOT_READY: expected one ARB VM role, found $($roles.Count)."
        return
    }
    $role = $roles[0]
    if ("$($role.OwnerNode)" -ne $env:COMPUTERNAME) {
        Write-Output "ARB_VM_ON_ANOTHER_MACHINE: the role is owned by $($role.OwnerNode). Run this check there."
        return
    }
    $vm = @($vms | Where-Object { $_.Name -eq $role.Name })
    $adapters = @($vm | Get-VMNetworkAdapter)
    $ipv4 = @($adapters | ForEach-Object { $_.IPAddresses } | Where-Object { $_ -match '^\d{1,3}(\.\d{1,3}){3}$' -and $_ -notlike '169.254.*' })
    $vmMac = (@($adapters | ForEach-Object { "$($_.MacAddress)" }) -join ',') -replace '[:-]', ''
    $mocMac = (@($mocNic | Where-Object { "$($_.name)" -like "$vmName*" } | ForEach-Object { "$($_.properties.macAddress)" }) -join ',') -replace '[:-]', ''
    if ($vm.Count -ne 1 -or "$($role.State)" -ne 'Online' -or "$($vm[0].State)" -ne 'Running' -or $ipv4.Count -gt 0 -or -not $mocMac -or $vmMac -ne $mocMac) {
        Write-Output "ARB_RESTART_NOT_READY: the problem isn't present now (role $($role.State), $($ipv4.Count) IPv4 address(es), VM MAC $vmMac, MOC MAC $mocMac). Run Step 1."
        return
    }
    Write-Output "ARB_RESTART_READY: role Online, VM Running with no IPv4 address, MAC address matches MOC."
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_RESTART_READY` | The problem is still present and nothing blocks the restart. | With the owner's approval, go to [Step 5](#step-5-shut-down-the-arb-vm). |
| `ARB_RESTART_NOT_READY` | The problem isn't present any more, or something blocks the restart, such as a solution update that is running or scheduled to start within the next hour. Nothing was changed. | Don't restart. If an update is running or scheduled, wait until it finishes or fails, then run [Step 1](#step-1-check-the-resource-bridge-vm). Otherwise run Step 1 and follow its result. |
| `ARB_VM_ON_ANOTHER_MACHINE` | This machine doesn't own the role. | Run this check on the machine it names. |

> [!WARNING]
> Don't use `Stop-ClusterGroup` or `Stop-ClusterResource` on the ARB VM's role. The role's offline action is **Save**, so they save the stuck VM and `Start-ClusterGroup` resumes it in the same state. Use the steps below, which shut down the guest operating system.

### Step 5: Shut down the ARB VM

Run this on the machine that owns the ARB VM's role (Step 1 names it). It checks again that the problem is still present, then asks the guest operating system to shut down and waits up to 4 minutes. If the guest can't take a shutdown request at all (its shutdown service doesn't answer, for example because no operating system is running), it changes nothing and sends you to Step 6.

**Changes:** shuts down the ARB VM's guest operating system, so the bridge stops. It doesn't change the VM's configuration, its disk, MOC, or other VMs.

**Plan for:** Azure Local VM and AKS Arc management from Azure is unavailable until the bridge is running again (about 5 to 10 minutes).

```powershell
& {
    $ErrorActionPreference = 'Stop'
    try {
        if (@(Get-SolutionUpdate | Where-Object { "$($_.State)" -match '^(Downloading|Preparing|HealthChecking|Installing)' }).Count -gt 0) {
            Write-Output 'ARB_VM_STOP_REFUSED: a solution update is running. Nothing was changed.'
            return
        }
        $vmName = "$((@(Get-MocVirtualMachine -Group management))[0].name)"
        $mocMac = (@(Get-MocNetworkInterface -Group management | Where-Object { "$($_.name)" -like "$vmName*" } | ForEach-Object { "$($_.properties.macAddress)" -replace '[:-]', '' }) -join ',').ToUpperInvariant()
        $roles = @(Get-ClusterGroup | Where-Object { $_.GroupType -eq 'VirtualMachine' -and $vmName -and $_.Name -like "$vmName*" })
    }
    catch {
        Write-Output "ARB_VM_STOP_REFUSED: the current state could not be read: $($_.Exception.Message)"
        return
    }
    if ($roles.Count -ne 1) {
        Write-Output "ARB_VM_STOP_REFUSED: expected one ARB VM role, found $($roles.Count). Nothing was changed."
        return
    }
    $role = $roles[0]
    if ("$($role.OwnerNode)" -ne $env:COMPUTERNAME) {
        Write-Output "ARB_VM_ON_ANOTHER_MACHINE: the role is owned by $($role.OwnerNode). Run this step there. Nothing was changed."
        return
    }
    $vm = Get-VM -Name $role.Name
    $adapters = @($vm | Get-VMNetworkAdapter)
    $ipv4 = @($adapters | ForEach-Object { $_.IPAddresses } | Where-Object { $_ -match '^\d{1,3}(\.\d{1,3}){3}$' -and $_ -notlike '169.254.*' })
    $vmMac = (@($adapters | ForEach-Object { "$($_.MacAddress)" }) -join ',').ToUpperInvariant()
    if ("$($role.State)" -ne 'Online' -or "$($vm.State)" -ne 'Running' -or $ipv4.Count -gt 0 -or -not $mocMac -or $vmMac -ne $mocMac) {
        Write-Output "ARB_VM_STOP_REFUSED: the problem isn't present now (role $($role.State), VM $($vm.State), $($ipv4.Count) IPv4 address(es), VM MAC $vmMac, MOC MAC $mocMac). Nothing was changed. Run Step 1."
        return
    }
    $shutdownIc = "$((Get-VMIntegrationService -VM $vm -Name Shutdown).PrimaryStatusDescription)"
    if ($shutdownIc -ne 'OK') {
        Write-Output "ARB_VM_STOP_NEEDS_FORCE: the guest can't take a shutdown request (shutdown service status: $shutdownIc). Nothing was changed."
        return
    }
    $job = Start-Job -ScriptBlock { param($name) Stop-VM -Name $name -ErrorAction Stop } -ArgumentList $role.Name
    try { $null = Wait-Job -Job $job -Timeout 240 } catch { }
    $jobState = "$($job.State)"
    $jobError = ''
    if ($jobState -ne 'Completed' -and $jobState -ne 'Failed') { Stop-Job -Job $job }
    try { Receive-Job -Job $job -ErrorAction Stop | Out-Null } catch { $jobError = $_.Exception.Message }
    Remove-Job -Job $job -Force
    $state = "$((Get-VM -Name $role.Name).State)"
    if ($state -eq 'Off') {
        Write-Output "ARB_VM_STOPPED: the ARB VM $($role.Name) is Off."
        return
    }
    Write-Output "ARB_VM_STOP_NEEDS_FORCE: the guest didn't shut down (VM state $state, shutdown job $jobState). $jobError"
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_VM_STOPPED` | The guest shut down and the VM is Off. | Go to [Step 7](#step-7-start-the-arb-vm). |
| `ARB_VM_STOP_NEEDS_FORCE` | The guest can't take a shutdown request (for example, no operating system is running), or it didn't shut down within 4 minutes. | Go to [Step 6](#step-6-turn-off-the-arb-vm-only-if-step-5-printed-arb_vm_stop_needs_force). |
| `ARB_VM_STOP_REFUSED` | A check failed and nothing was changed. | Read the reason it prints and run Step 1 again. |
| `ARB_VM_ON_ANOTHER_MACHINE` | This machine doesn't own the role. | Run Step 5 on the machine it names. |

### Step 6: Turn off the ARB VM (only if Step 5 printed ARB_VM_STOP_NEEDS_FORCE)

`Stop-VM -TurnOff` turns the VM off at once, without asking the guest to shut down. Use it only when the guest can't take a shutdown request or didn't finish one (`Stop-VM -Force` would only ask the guest again).

> [!WARNING]
> Turning off the VM is like pulling its power. If the guest is still writing to its disk, data that wasn't written yet is lost. Use this step only after Step 5 printed `ARB_VM_STOP_NEEDS_FORCE`.

**Changes:** forces the ARB VM off. It doesn't change the VM's configuration, its disk, MOC, or other VMs.

**Plan for:** the same management outage as Step 5.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $roles = @(Get-ClusterGroup | Where-Object { $_.GroupType -eq 'VirtualMachine' -and $_.Name -match '^[0-9a-f]{40,50}-control-plan' })
    if ($roles.Count -ne 1) {
        Write-Output "ARB_VM_STOP_FAILED: expected one ARB VM role, found $($roles.Count). Nothing was changed."
        return
    }
    $role = $roles[0]
    if ("$($role.OwnerNode)" -ne $env:COMPUTERNAME) {
        Write-Output "ARB_VM_ON_ANOTHER_MACHINE: the role is owned by $($role.OwnerNode). Run this step there. Nothing was changed."
        return
    }
    $vm = Get-VM -Name $role.Name
    if ("$($vm.State)" -eq 'Off') {
        Write-Output "ARB_VM_STOPPED: the ARB VM $($role.Name) is already Off."
        return
    }
    $ipv4 = @($vm | Get-VMNetworkAdapter | ForEach-Object { $_.IPAddresses } | Where-Object { $_ -match '^\d{1,3}(\.\d{1,3}){3}$' -and $_ -notlike '169.254.*' })
    if ($ipv4.Count -gt 0) {
        Write-Output "ARB_VM_STOP_FAILED: the VM now has IPv4 addresses ($($ipv4 -join ', ')). Nothing was changed. Run Step 1."
        return
    }
    try {
        Stop-VM -Name $role.Name -TurnOff
    }
    catch {
        Write-Output "ARB_VM_STOP_FAILED: $($_.Exception.Message)"
        return
    }
    $state = "$((Get-VM -Name $role.Name).State)"
    if ($state -eq 'Off') {
        Write-Output "ARB_VM_STOPPED: the ARB VM $($role.Name) is Off."
        return
    }
    Write-Output "ARB_VM_STOP_FAILED: the VM is $state."
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_VM_STOPPED` | The VM is Off. | Go to [Step 7](#step-7-start-the-arb-vm). |
| `ARB_VM_STOP_FAILED` | The VM couldn't be turned off, it has IPv4 addresses now, or exactly one ARB VM role couldn't be found. | Don't try anything else on the VM. Contact Microsoft Support with the output; see [When to contact Microsoft Support](#when-to-contact-microsoft-support). |
| `ARB_VM_ON_ANOTHER_MACHINE` | This machine doesn't own the role. | Run Step 6 on the machine it names. |

### Step 7: Start the ARB VM

Run this on the machine that owns the ARB VM's role. It starts the VM through its cluster role and waits up to 2 minutes for it to run.

**Changes:** starts the ARB VM. It doesn't change the VM's configuration or other VMs.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $roles = @(Get-ClusterGroup | Where-Object { $_.GroupType -eq 'VirtualMachine' -and $_.Name -match '^[0-9a-f]{40,50}-control-plan' })
    if ($roles.Count -ne 1) {
        Write-Output "ARB_VM_START_FAILED: expected one ARB VM role, found $($roles.Count). Nothing was started."
        return
    }
    $role = $roles[0]
    if ("$($role.OwnerNode)" -ne $env:COMPUTERNAME) {
        Write-Output "ARB_VM_ON_ANOTHER_MACHINE: the role is owned by $($role.OwnerNode). Run this step there. Nothing was started."
        return
    }
    try {
        if ("$((Get-VM -Name $role.Name).State)" -eq 'Off') {
            if ("$((Get-ClusterGroup -Name $role.Name).State)" -eq 'Online') { Start-VM -Name $role.Name }
            else { Start-ClusterGroup -Name $role.Name -Wait 0 | Out-Null }
        }
    }
    catch {
        Write-Output "ARB_VM_START_FAILED: $($_.Exception.Message)"
        return
    }
    $deadline = (Get-Date).AddSeconds(120)
    do {
        Start-Sleep -Seconds 5
        $vmState = "$((Get-VM -Name $role.Name).State)"
        $roleState = "$((Get-ClusterGroup -Name $role.Name).State)"
    } while (($vmState -ne 'Running' -or $roleState -ne 'Online') -and (Get-Date) -lt $deadline)
    if ($vmState -eq 'Running' -and $roleState -eq 'Online') {
        Write-Output "ARB_VM_STARTED: the role is Online and the VM is Running."
        return
    }
    Write-Output "ARB_VM_START_FAILED: the role is $roleState and the VM is $vmState."
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_VM_STARTED` | The role is Online and the VM is Running. | Go to [Verify the fix](#verify-the-fix). |
| `ARB_VM_START_FAILED` | The VM didn't start within 2 minutes, or exactly one ARB VM role couldn't be found. | Run Step 7 once more. If it prints `ARB_VM_START_FAILED` again, contact Microsoft Support with the output; see [When to contact Microsoft Support](#when-to-contact-microsoft-support). |
| `ARB_VM_ON_ANOTHER_MACHINE` | This machine doesn't own the role. | Run Step 7 on the machine it names. |

### If Step 1 prints ARB_VM_MAC_MISMATCH

This applies only when Step 1 printed `ARB_VM_MAC_MISMATCH`. For any other result, follow Step 1's result table.

**Operator action.** The cluster administrator opens a support request in the Azure portal with the full output of Step 1, and doesn't restart or change the ARB VM. The guest configures its IPv4 addresses on the network adapter with the MAC address MOC recorded, so with a different MAC address it can't configure them, and a restart doesn't change that. Done when the support request in the Azure portal includes the Step 1 output.

## Verify the fix

### Step 8: Wait for the IPv4 addresses

This read-only check waits up to 4 minutes for the ARB VM to get its IPv4 addresses back. Run it on the machine that owns the role.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $roles = @(Get-ClusterGroup | Where-Object { $_.GroupType -eq 'VirtualMachine' -and $_.Name -match '^[0-9a-f]{40,50}-control-plan' })
    if ($roles.Count -ne 1) {
        Write-Output "ARB_STATE_UNAVAILABLE: expected one ARB VM role, found $($roles.Count)."
        return
    }
    $role = $roles[0]
    if ("$($role.OwnerNode)" -ne $env:COMPUTERNAME) {
        Write-Output "ARB_VM_ON_ANOTHER_MACHINE: the role is owned by $($role.OwnerNode). Run this check there."
        return
    }
    $deadline = (Get-Date).AddSeconds(240)
    do {
        $ipv4 = @(Get-VM -Name $role.Name | Get-VMNetworkAdapter | ForEach-Object { $_.IPAddresses } | Where-Object { $_ -match '^\d{1,3}(\.\d{1,3}){3}$' -and $_ -notlike '169.254.*' })
        if ($ipv4.Count -gt 0) { break }
        Start-Sleep -Seconds 10
    } while ((Get-Date) -lt $deadline)
    if ($ipv4.Count -gt 0) {
        Write-Output "ARB_VM_HAS_IPV4: $($ipv4 -join ', ')"
        return
    }
    Write-Output 'ARB_VM_STILL_NO_IPV4: no IPv4 address yet.'
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_VM_HAS_IPV4` | The guest started and configured its addresses. A healthy bridge shows two IPv4 addresses. | Check the bridge in Azure (below). |
| `ARB_VM_STILL_NO_IPV4` | The guest hasn't configured its addresses yet. | Run Step 8 once more. If it prints `ARB_VM_STILL_NO_IPV4` again, contact Microsoft Support with the output of Steps 1, 5, and 8. |
| `ARB_VM_ON_ANOTHER_MACHINE` | This machine doesn't own the role. | Run Step 8 on the machine it names. |
| `ARB_STATE_UNAVAILABLE` | Exactly one ARB VM role couldn't be found. | Run [Step 1](#step-1-check-the-resource-bridge-vm). If it also can't find the ARB VM, contact Microsoft Support with the output of Steps 1, 7, and 8. |

**Operator action.** After Step 8 prints `ARB_VM_HAS_IPV4`, the cluster administrator opens the Arc resource bridge resource of this cluster in the Azure portal and checks its **Status**. It shows **Running** again after the Kubernetes services in the bridge start, typically a few minutes after Step 8 printed `ARB_VM_HAS_IPV4`. If it still shows **Offline** 30 minutes after Step 8 printed `ARB_VM_HAS_IPV4`, contact Microsoft Support. Done when the Azure portal shows the resource bridge **Status** as **Running**.

## Rollback

Steps 1, 2b, 4, and 8 only read state, and restarting the ARB VM (Steps 5 to 7) changes no configuration, so there is nothing to undo for them. Starting the ARB VM again is part of the procedure: the result table of [Step 7](#step-7-start-the-arb-vm) covers a VM that doesn't start.

Step 2 can install the `Support.AksArc` module for all users. To remove it, run `Uninstall-Module -Name Support.AksArc -AllVersions` in Windows PowerShell 5.1. The MOC fixes of Step 3 have no rollback, as the Support.AksArc module article describes.

## When to contact Microsoft Support

Contact Microsoft Support and include the output of every step you ran if:

- Step 1 prints `ARB_VM_MAC_MISMATCH`.
- MOC is unhealthy and Step 3 can't fix it, or Step 2b prints `MOC_UNHEALTHY`.
- Step 6 prints `ARB_VM_STOP_FAILED`, or Step 7 can't start the VM.
- The VM has no IPv4 address after the restart (Step 8 prints `ARB_VM_STILL_NO_IPV4` twice).
- The ARB VM loses its IPv4 addresses again after a later power loss or restart. Repeated Emergency Mode can mean the guest's file system is damaged.

## Related documentation

- [Update fails with ARB offline](../Update/Update-fails-with-ARB-offline.md): the ARB VM's cluster role is Offline.
- [Arc resource bridge overview](https://learn.microsoft.com/azure/azure-arc/resource-bridge/overview)
- [Troubleshoot Arc resource bridge issues](https://learn.microsoft.com/azure/azure-arc/resource-bridge/troubleshoot-resource-bridge)
- [Support.AksArc module on the PowerShell Gallery](https://www.powershellgallery.com/packages/Support.AksArc)
