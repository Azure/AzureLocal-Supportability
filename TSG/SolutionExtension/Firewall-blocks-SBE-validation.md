# Solution Builder Extension (SBE) validation blocked by firewall

# Symptoms

Attempting to deploy Azure Local fails with:
- **Description**: Invoke Environment Checker action plan.
- **Exception**:
   - 2411 and older: `Exception calling "ValidateSbePackagePreDeployment" with "5" argument(s): "An error occurred while sending the request."`.
   - 2502 and newer: `Error downloading SBE manifest from 'https://aka.ms/AzureStackSBEUpdate/...' with error '<more details here>`. this is a newer version of the same exception message that goes on to provide details about which endpoint was blocked by the firewall

See below for an example image of how this is reported by the portal for Azure Local version 10.2411.x:
![firewall-blocks-sbe-manifest.png](./images/firewall-blocks-sbe-manifest.png)

# Issue Validation

An exception similar to above is reported that specifically includes the message `Exception calling "ValidateSbePackagePreDeployment" with "5" argument(s): "An error occurred while sending the request."`.

This indicates the request to reach the online Solution Builder Extension (SBE) update manifest for the hardware vendor failed.  

To check whether a node can reach the SBE manifest, run this in PowerShell on one of the nodes. First set `$sbeFamily` to the name from the list under **Cause** that matches your server manufacturer or SBE family (the last part of the aka.ms address). It downloads the manifest, which changes nothing, checks that what it downloaded is an SBE manifest, and prints one result line. If your environment requires a proxy server for outbound access, add `-Proxy` with your proxy address to the `Invoke-WebRequest` command. `Invoke-WebRequest` uses the proxy settings of the user who runs it, while the deployment uses the machine's proxy settings, so if the two differ the check can give a different result from the deployment.

```powershell
& {
    # Replace the placeholder with the name from the list under Cause that matches your server manufacturer or SBE family.
    $sbeFamily = '<SBE family from the list under Cause>'
    if ($sbeFamily -notmatch '^[A-Za-z0-9-]+$') {
        'SBE_MANIFEST_CHECK_NOT_CONFIGURED'
        'Set $sbeFamily to the name from the list under Cause, then run the check again.'
        return
    }
    $uri = "https://aka.ms/AzureStackSBEUpdate/$sbeFamily"
    try {
        $response = Invoke-WebRequest -Uri $uri -UseBasicParsing -TimeoutSec 60 -ErrorAction Stop
    } catch {
        'SBE_MANIFEST_DOWNLOAD_FAILED'
        "Couldn't download the SBE manifest from $uri : $($_.Exception.Message)"
        return
    }
    $finalUri = if ($response.BaseResponse.ResponseUri) { $response.BaseResponse.ResponseUri } else { $response.BaseResponse.RequestMessage.RequestUri }
    $content = $response.Content
    if ($content -is [byte[]]) { $content = [System.Text.Encoding]::UTF8.GetString($content) }
    if ("$finalUri" -match '^https?://(www\.)?bing\.com/') {
        'SBE_MANIFEST_NAME_UNKNOWN'
        "aka.ms doesn't know the name '$sbeFamily' and redirected $uri to $finalUri. Check the name against the list under Cause, then run the check again."
    } elseif ("$content" -notmatch '<SBEUpdatesManifest') {
        'SBE_MANIFEST_NOT_A_MANIFEST'
        "$uri redirected to $finalUri, but the response isn't an SBE manifest."
    } else {
        'SBE_MANIFEST_DOWNLOAD_OK'
        "Downloaded the SBE manifest from $uri (redirected to $finalUri)."
    }
}
```

- `SBE_MANIFEST_CHECK_NOT_CONFIGURED`: `$sbeFamily` still holds the placeholder. Set it and run the check again.
- `SBE_MANIFEST_DOWNLOAD_FAILED`: the node couldn't download the manifest. The line after it shows the error, which usually names the address that couldn't be reached. This is the issue; go to **Mitigation Details**.
- `SBE_MANIFEST_NAME_UNKNOWN`: aka.ms doesn't know the name in `$sbeFamily` and sent the request to a Bing search page, so the check didn't test the manifest download. `Manufacturer-as-reported-by-BIOS` in the list is a placeholder, not a name to use. Set `$sbeFamily` to the name that matches your hardware and run the check again.
- `SBE_MANIFEST_NOT_A_MANIFEST`: the node got an answer, but not an SBE manifest, for example a page from a firewall or proxy. Treat this as blocked: the line after it shows the address the request ended at. Go to **Mitigation Details**.
- `SBE_MANIFEST_DOWNLOAD_OK`: the node downloaded the manifest. The line after it shows the address the aka.ms link redirected to. Outbound access to the SBE manifest is not blocked from this node.

# Cause

The deployment process for Azure Local uses the solution extension that is located on each system at `C:\SBE` to perform hardware update and configuration tasks during the deployment process. The predeployment validation logic needs to be able to access the online manifest from your hardware vendor to assure an invalid or recalled extension has not been placed at `C:\SBE`.

The most common cause of this issue is the firewall blocking access to one of the following addresses or the redirection target of one of those addresses.

Note: Each Azure Local instance uses the BIOS reported manufacturer to determine which solution extension updates are available using a vendor-specific redirection URI (pick the address that matches your server Manufacturer or SBE family):

- https://aka.ms/AzureStackSBEUpdate/DataON
- https://aka.ms/AzureStackSBEUpdate/Dell
- https://aka.ms/AzureStackSBEUpdate/HitachiVantara
- https://aka.ms/AzureStackSBEUpdate/HPE
- https://aka.ms/AzureStackSBEUpdate/HPE-ProLiant-Standard
- https://aka.ms/AzureStackSBEUpdate/Lenovo
- https://aka.ms/AzureStackSBEUpdate/Manufacturer-as-reported-by-BIOS

# Mitigation Details

Adjust your firewall rules to allow outbound https (port 443) access to the following 3 endpoints:

1. The redirection target of the appropriate aka.ms link in the list above
2. **aka.ms**  - This redirects Azure Local instances to hardware vendor specific SBE manifest endpoints
3. **redirectiontool.trafficmanager.net**  - This is part of the Microsoft service that implements the aka.ms redirection

**TIP:** To determine the redirection target you can just click on the appropriate aka.ms link above in your browser and note the URL that it redirects to in your browser address bar.

After you change the firewall rules, run the check in **Issue Validation** again from a node. It should print `SBE_MANIFEST_DOWNLOAD_OK`.

If in doubt, please review the documentation provided by your hardware vendor as part of the Solution Builder Extension (SBE) for guidance on firewall rules required to support their extension.
