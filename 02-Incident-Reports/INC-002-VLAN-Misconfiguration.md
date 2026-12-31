# INC-002 – VLAN Misconfiguration

## Incident Summary
A Finance department workstation lost connectivity to its default gateway due to an incorrect access VLAN assignment on switch SW1.

## Impact
The affected Finance workstation could not communicate with its default gateway or access network resources.

## Troubleshooting and Findings

**Commands used:**
```cisco
show vlan brief
show interfaces Ethernet0/3 switchport
show interfaces Ethernet0/3
show mac address-table
```

**Findings:**
- Ethernet0/3 was incorrectly assigned to VLAN 10 (Admin).
- The affected workstation belonged to VLAN 20 (Finance).
- The workstation retained its IP address `192.168.1.66/26`.
- It could not reach its Finance gateway `192.168.1.65`.

## Root Cause
Incorrect access VLAN configuration on switch SW1 Ethernet0/3. The port was assigned to VLAN 10 instead of VLAN 20.

## Corrective Action
Restored the correct VLAN assignment:

```cisco
configure terminal
interface Ethernet0/3
switchport mode access
switchport access vlan 20
end
```

## Validation
- Ethernet0/3 returned to an operational up/up state.
- VLAN 20 membership was verified.
- Finance workstation successfully pinged `192.168.1.65`.
- Finance workstation successfully pinged `192.168.1.1`.
- Both connectivity tests returned 5/5 successful replies.

## Final Status
**Resolved** – Correct VLAN assignment restored and network connectivity verified.

## Learning Outcome
Learned how incorrect access VLAN assignments affect endpoint connectivity and how to troubleshoot VLAN membership using Cisco IOS commands.
