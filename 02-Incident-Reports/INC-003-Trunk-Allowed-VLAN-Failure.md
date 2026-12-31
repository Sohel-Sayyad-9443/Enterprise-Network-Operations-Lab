# INC-003 – Trunk Allowed-VLAN Failure

## Incident Summary
The CS/Reception department experienced network connectivity issues because VLAN 30 was missing from the allowed VLAN list on the trunk interface.

## Impact
The affected VLAN 30 workstation could not communicate across the trunk and failed to obtain an IP address through DHCP.

## Troubleshooting
**Commands used:**
```cisco
show interfaces trunk
show interfaces Ethernet0/0 switchport
show vlan brief
show mac address-table
```

## Root Cause
VLAN 30 was accidentally removed from the allowed VLAN list on SW1 Ethernet0/0.

## Corrective Action
Restored VLAN 30 on the trunk interface:

```cisco
configure terminal
interface Ethernet0/0
switchport trunk allowed vlan 10,20,30
end
```

## Validation
- Verified VLANs 10, 20 and 30 on the trunk.
- Restored DHCP functionality.
- Confirmed recovery of the affected network.

## Final Status
**Resolved** – Trunk VLAN configuration restored and DHCP functionality recovered.

## Learning Outcome
Learned how trunk allowed-VLAN restrictions affect VLAN traffic and DHCP communication across switches.
