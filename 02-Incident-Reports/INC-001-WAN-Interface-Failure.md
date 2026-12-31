

# INC-001 — WAN Interface Failure

## 1. Incident Details

- Incident ID: INC-001
- Incident Title: WAN Interface Failure
- Priority: P2
- Category: Network Connectivity
- Affected Device: R1
- Affected Interface: FastEthernet2/0
- Environment: GNS3 SOHO Network
- Status: Resolved
- Incident Type: Controlled Lab Simulation

## 2. Problem Description

### Reported Symptoms
Internet connectivity became unavailable during a controlled WAN failure simulation.

### Business Impact
Simulated SOHO users across the internal VLANs were unable to access external networks.

### Detection Method
- Cisco IOS interface status verification
- Internet connectivity testing
- Router system log analysis
- Zabbix monitoring and alert integration

## 3. Troubleshooting and Investigation

### Initial Checks

The following checks were performed to identify the cause of the connectivity failure:

- Checked router interface status.
- Inspected WAN interface details and counters.
- Verified the routing table.
- Tested internet connectivity.
- Reviewed router system logs.

### Commands Executed

```cisco
show ip interface brief
show interfaces FastEthernet2/0
show ip route
ping 8.8.8.8
show logging
show ip nat statistics
```

### Observations

1. FastEthernet2/0 showed administratively down/down.
2. The DHCP-assigned WAN IP address was unavailable.
3. The default route through 192.168.42.1 was missing.
4. Internet connectivity test failed with 0% success.
5. Router logs confirmed that FastEthernet2/0 was administratively shut down.
6. Internal VLAN and monitoring interfaces remained operational.

## 4. Root Cause Analysis

The WAN interface FastEthernet2/0 was administratively shut down during the controlled lab simulation.

This resulted in the loss of the DHCP-assigned WAN IP address and removal of the default route, causing internet connectivity to fail.

## 5. Resolution

### Corrective Actions

Restored the WAN interface using the following Cisco IOS commands:

```cisco
configure terminal
interface FastEthernet2/0
no shutdown
end
```

### Validation and Testing

After restoring the interface, the following results were observed:

- FastEthernet2/0 returned to up/up.
- DHCP-assigned IP address 192.168.42.52 was restored.
- Default route through 192.168.42.1 returned.
- Internet connectivity was restored.
- Ping to 8.8.8.8 succeeded with 5/5 packets.

### NAT Verification

Verified NAT configuration using:

```cisco
show ip nat statistics
```

Confirmed FastEthernet2/0 as the outside interface and all three VLAN subinterfaces as inside interfaces.

## 6. Incident Closure

- Final Status: Resolved
- Resolution Summary: Restored WAN connectivity by enabling FastEthernet2/0 and verified DHCP address assignment, routing and internet connectivity.
- Preventive Measures:
  - Monitor WAN interface availability.
  - Configure suitable interface-down alerts.
  - Regularly verify WAN connectivity and routing.
- Lessons Learned:
  - Understanding administrative and operational interface states.
  - Identifying the impact of WAN interface failure.
  - Troubleshooting DHCP and default route availability.
  - Applying structured network troubleshooting and recovery procedures.

## Evidence

The following evidence was collected during the simulation:

1. Router interface status before and after recovery.
2. Routing table before and after recovery.
3. Failed internet connectivity test.
4. Successful internet connectivity test after recovery.
5. Router system logs showing the interface state change.
6. NAT statistics after recovery.

