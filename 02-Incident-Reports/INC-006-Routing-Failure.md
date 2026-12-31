# INC-006 – Routing Failure (OSPF)

## Incident Summary
Connectivity between the existing SOHO network and the remote LAN was interrupted due to an OSPF adjacency failure between R1 and R2.

## Impact
The existing VLANs could not reach the remote network `192.168.2.0/24` while the OSPF neighbour relationship was down.

## Troubleshooting

**Commands used:**
```cisco
show ip ospf neighbor
show ip route ospf
show ip route 192.168.2.0
show ip interface brief
```

## Root Cause
The transit interface connecting R1 and R2 was administratively shut down, causing the OSPF adjacency to fail and the remote network route to be withdrawn.

## Corrective Action
Restored the transit interface on R2:

```cisco
configure terminal
interface <R1-connected-interface>
no shutdown
end
```

## Validation
- OSPF neighbour relationship was restored.
- OSPF routes were available again.
- Connectivity between the existing VLANs and remote LAN was restored.
- Remote VPCS communication was verified.

## Final Status
**Resolved** – OSPF adjacency and inter-network connectivity restored.

## Learning Outcome
Practised troubleshooting OSPF neighbour failures, checking routing tables and restoring connectivity between multiple networks.
