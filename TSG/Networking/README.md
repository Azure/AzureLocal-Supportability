# TSG and Reference Documents for Azure Local Networking

For Network Environment Validator Resources, see [TSG/EnvironmentValidator/Networking/README.md](../EnvironmentValidator/Networking/README.md).

## 📚 Table of Contents

### Arc Enabled SDN
- [Troubleshoot: Conflicting SCVMM Certificate Breaks SDN Connectivity on Azure Local](Arc-Enabled-SDN/NCHostAgent-unable-to-connect-to-ApiService-due-to-SCVMM-certificate.md)

### Arc Gateway & Outbound Connectivity
- [Deep Dive: Arc Gateway Outbound Traffic](Arc-Gateway-Outbound-Connectivity/DeepDive-ArcGateway-Outbound-Traffic.md)
- [Troubleshoot: General Outbound Connectivity](Arc-Gateway-Outbound-Connectivity/Troubleshoot-Outbound-Connectivity.md)

| Article | Type | Applicable products | Owner |
| --- | --- | --- | --- |
| [General Outbound Connectivity](Arc-Gateway-Outbound-Connectivity/Troubleshoot-Outbound-Connectivity.md) | Troubleshoot | Azure Local, connected hyperconverged and disaggregated | Neil Bird (@NeilBird) |

### Top of Rack Switch Configuration
- [Overview: Azure-Local-Deployment-Pattern](Top-Of-Rack-Switch/Overview-Azure-Local-Deployment-Pattern.md)
- [Reference: 2-Node Switchless Storage](Top-Of-Rack-Switch/Reference-TOR-2Node-Switchless-Storage.md)
- [Reference: Disaggregated Switched Storage](Top-Of-Rack-Switch/Reference-TOR-Disaggregated-Switched-Storage.md)
- [Reference: Fully Converged Storage](Top-Of-Rack-Switch/Reference-TOR-Fully-Converged-Storage.md)
- [Reference: BGP Configuration](Top-Of-Rack-Switch/Reference-TOR-BGP.md)
- [Reference: Explicit Congestion Notification](Top-Of-Rack-Switch/Reference-TOR-Explicit-Congestion-Notification.md)
- [Reference: QoS Policy Configuration](Top-Of-Rack-Switch/Reference-TOR-QOS-Policy-Configuration.md)
- [Troubleshoot: TOR Connectivity Issues](Top-Of-Rack-Switch/Troubleshoot-TOR-Connectivity-Issues.md)
- [Troubleshoot: LLDP, DCBX, and PFC Configuration for RoCEv2](Top-Of-Rack-Switch/Troubleshoot-TOR-LLDP-DCBX-PFC-RoCEv2.md)

### SDN Express
- [How To: SDN Layer 3 Gateway Configuration](SDN-Express/HowTo-SDNExpress-SDN-Layer3-Gateway-Configuration.md)
- [Troubleshoot: Host Unreachable](SDN-Express/Troubleshoot-SDNExpress-HealthAlert-HostUnreachable.md)
- [Troubleshoot: Outbound Connectivity Issues with NAT](SDN-Express/Troubleshoot-SDNExpress-Outbound-Connectivity-Issues-When-Using-Outbound-NAT.md)
- [Troubleshoot: NcHostAgent Unable to Connect to ApiService After Solution Update](SDN-Express/Troubleshoot-SDNExpress-NcHostAgent-Unable-To-Connect-ApiService-After-Solution-Update.md)
- [Troubleshoot: Recreate Intent Without SR-IOV](SDN-Express/Troubleshoot-SDNExpress-Recreate-Intent-No-SRIOV.md)

### Host Network
- [How To: Change the Storage RDMA Transport Between iWARP and RoCEv2](Host-Network/HowTo-HostNetwork-Change-RDMA-Transport-iWARP-RoCEv2.md)
- [Troubleshoot: Merged Storage Cluster Networks block Update](Host-Network/Troubleshoot-ClusterNetworks-MergedStorageNetworksBlockUpdate.md)
- [Troubleshoot: Network ATC Intent Status Flapping](Host-Network/Troubleshoot-NetworkATC-Intent-Status-Flapping.md)

| Article | Type | Applicable products | Owner | Validation grade | Automation readiness | Last validation |
| --- | --- | --- | --- | --- | --- | --- |
| [Network ATC Intent Status Flapping](Host-Network/Troubleshoot-NetworkATC-Intent-Status-Flapping.md) | Troubleshoot | Azure Local | Windows Network ATC | Not graded | Manual | Not validated |

| Article | Type | Applicable products | Owner |
| --- | --- | --- | --- |
| [Change the Storage RDMA Transport Between iWARP and RoCEv2](Host-Network/HowTo-HostNetwork-Change-RDMA-Transport-iWARP-RoCEv2.md) | How-to | Azure Local, hyperconverged | John Neemes (@joneemes_microsoft) |

### Diagnostics
- [How to collect SDN or Networking related logs](Diagnostics/HowTo-Diagnostic-SendNetworkingLogs.md)

---

## Contributing

For component contribution guidelines see [CONTRIBUTING.md](CONTRIBUTING.md).
For universal contribution guidelines see [../../CONTRIBUTING.md](../../CONTRIBUTING.md)
