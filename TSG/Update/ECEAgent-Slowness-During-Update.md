# ECEAgent Causing Slowness during Update

# Symptoms

The slowness can cause the update to take significantly longer than expected and possibly timeout. The exact symptom of this issue is that the step with name 'Failover ECE Service to new Node' takes a long time to complete. If this step takes longer than 15 minutes to complete the cluster  is likely experiencing this issue. The portal will look like the screenshot below and get stuck for a long time.
![alt text](ECESlownessPortalExample.png)

# Issue Validation
This detection script can be used to detect if ECE is experiencing the issue while an update is running. If the update is not currently running but the previous update got stuck and the portal looked like the screen shot above apply the remediation and then retry the update. If the update gets stuck while it is in progress, run the detection script and follow its recommendations. Run the restart remediation at most once per update: if the step gets stuck again after one restart, including in a retried update, don't run the restart again; contact Microsoft Support.

The script counts the 15 minutes from the start of the current attempt of the step. On builds that don't record a separate start time for each attempt, it counts a retried update's time from the start of the retry instead, so it can report the issue early if the retry took more than 15 minutes to reach the step. For a retried update, run the script only after the retry has been on the 'Failover ECE Service to new Node' step for 15 minutes.

``` Powershell

function CheckForAgentUpdateSlowness()
{

    Import-Module ECEClient

    $ErrorActionPreference = "Stop"

    $eceClient = Create-ECEClusterServiceClient
    try
    {
        $plans = $eceClient.GetActionPlanInstances().GetAwaiter().GetResult()

    }
    catch
    {
        $ErrorMsg = "There was an error retrieving action plan information from the ECE service. Please try again in a few minutes"
        throw $ErrorMsg
    }

    $masUpdate = $plans | Where-Object { ($null -ne $_.ActionPlanName ) -and (($_.ActionPlanName -match "MAS Update")) }

    $sortedMASUpdate = @( $masUpdate | Sort-Object LastModifiedDateTime )

    $mostRecentMASUpdate = $sortedMASUpdate[-1]

    if ($mostRecentMASUpdate -ne $null )
    {
        $xml = $mostRecentMASUpdate.ProgressAsXml

        $task = Select-Xml -XPath "//Step[@Name='Failover ECE Service to new Node']" -Content $xml | Select-Object -ExpandProperty Node | Select-Object -exp Task

        if (@($task).Count -ne 1 -or -not $task.StartTimeUtc)
        {
            Write-Host "Cannot tell: the most recent update does not have exactly one started 'Failover ECE Service to new Node' step"
            return
        }

        # Measure from the start of the current attempt. A retried update keeps the step's original StartTimeUtc,
        # so use LastAttemptStartTimeUtc when it is there and never count from before the plan started.
        $styles = [System.Globalization.DateTimeStyles]::AdjustToUniversal -bor [System.Globalization.DateTimeStyles]::AssumeUniversal
        $startTime = [DateTime]::Parse($task.StartTimeUtc, [System.Globalization.CultureInfo]::InvariantCulture, $styles)

        if ($task.LastAttemptStartTimeUtc)
        {
            $lastAttemptStart = [DateTime]::Parse($task.LastAttemptStartTimeUtc, [System.Globalization.CultureInfo]::InvariantCulture, $styles)
            if ($lastAttemptStart -gt $startTime) { $startTime = $lastAttemptStart }
        }

        if ($mostRecentMASUpdate.StartDateTime)
        {
            $planStart = [DateTime]$mostRecentMASUpdate.StartDateTime
            if ($planStart.Kind -eq [DateTimeKind]::Local) { $planStart = $planStart.ToUniversalTime() }
            else { $planStart = [DateTime]::SpecifyKind($planStart, [DateTimeKind]::Utc) }
            if ($planStart -gt $startTime) { $startTime = $planStart }
        }

        $endTime = $task.EndTimeUtc

        if ($mostRecentMASUpdate.Status -eq "Running" -or $mostRecentMASUpdate.Status -eq "Waiting" -or $mostRecentMASUpdate.Status -eq "Pending" )
        {
            if  ((-not $endTime) -and $startTime.AddMinutes(15) -lt [DateTime]::UtcNow)
            {
                Write-Host "ECE slowness issue detected. Please run the agent restart remediation from the ECEAgent Causing Slowness during Update TSG"
                return
            }
        }
    }

    Write-Host "An update is not running or the slowness issue was not detected"
}

CheckForAgentUpdateSlowness

```


# Mitigation Details  

Running the below command from one of the cluster nodes while the agent is stuck should clear up the slowness and the update should auto remediate its state. The script forces a restart of the ECEAgent on all of the nodes in the cluster. The ECEAgent service is configured to restart itself a few seconds after its process stops, so the script's `Start-Service` call only makes sure the service is running; do not replace it with starting the program file directly, which runs a second copy outside the service.

Run it only when the detection script above reports "ECE slowness issue detected", or when a previous update got stuck at the 'Failover ECE Service to new Node' step as described in Issue Validation. Run it at most once per update, counting a retried update as the same update.

**Changes:** On every cluster node, the script force-stops the ECEAgent process and then makes sure the `ECEAgent` service is running again. Any work the agent is doing on that node at that moment is interrupted. It does not restart the nodes or any virtual machines, and it does not change the update or the cluster configuration.

**Plan for:** The agents on all nodes restart at the same time, so run it while the update is stuck, not during other cluster maintenance. The update continues on its own once the agents are running again.

``` Powershell 
 $scriptBlock = {
            try {
                Write-Host "Running ECEAgent service restart on $(hostname)"
                $eceagent = Get-WmiObject -Class Win32_Service -Filter "Name='ECEAgent'"
                Stop-Process $eceagent.ProcessId -Force
                Start-Sleep -Seconds 5
                $eceagent = Get-WmiObject -Class Win32_Service -Filter "Name='ECEAgent'"
                
                $retry = 0
                $startError = $null
                while ($eceagent.State -ne "Running")
                {
                    try {
                        Start-Service -Name ECEAgent -ErrorAction Stop
                    }
                    catch {
                        $startError = $_.Exception.Message
                    }
                    $eceagent = Get-WmiObject -Class Win32_Service -Filter "Name='ECEAgent'"
                    if(($eceagent.State -ne "Running") -and (++$retry -ge 5))
                    {
                        $reason = if ($startError) { $startError } else { "the service state is $($eceagent.State)" }
                        throw "Failed to start ECEAgent during agent restart on $(hostname): $reason"
                    }
                    Start-Sleep -Seconds 1
                }
                Write-Host "ECE Agent service was restarted on $(hostname)"
            }
            catch {
                throw "Failed to restart ECEAgent on $(hostname): $($_.Exception.Message)"
            }
        }
    $nodes = Get-Clusternode | select -expandproperty Name

    
    
    Invoke-Command -ComputerName $nodes -ScriptBlock $scriptBlock -Verbose -ErrorAction 'Stop'
```

To confirm the restart, run this on each cluster node:

``` Powershell
Get-Service -Name ECEAgent | Select-Object Name, Status
```

Expected result: `Status` is `Running` on every node. Then watch the update: the 'Failover ECE Service to new Node' step should finish. If the step is still running 15 minutes after the restart, or it gets stuck again later, including in a retried update, don't run the restart again; contact Microsoft Support with the update's progress and the time you ran the restart.

**If the agent doesn't start on a node:** The script stops with "Failed to restart ECEAgent on <node>: <reason>". There is nothing to roll back: the script only stops the agent process and starts the service, and it doesn't change the service's settings. To recover, sign in to that node, run `Start-Service -Name ECEAgent`, and check `Get-Service -Name ECEAgent` again. If the service still doesn't reach `Running`, stop here and don't retry the update. Contact Microsoft Support with the node name and the message the script printed.