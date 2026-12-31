# INC-005 – ACL Misconfiguration

## Incident Summary
A Finance workstation experienced connectivity failure because an incorrectly configured extended ACL blocked ICMP traffic to its default gateway.

## Impact
The affected Finance workstation could not communicate with its default gateway through ICMP.

## Troubleshooting

**Commands used:**
```cisco
show access-lists 101
show ip interface FastEthernet0/0.20
```

**Findings:**
- ACL 101 was applied inbound on FastEthernet0/0.20.
- The deny rule blocked ICMP echo traffic from 192.168.1.66 to 192.168.1.65.
- The deny rule recorded five matches.
- The workstation received an administratively prohibited response.

## Root Cause
An incorrect extended ACL rule blocked permitted ICMP traffic from the Finance workstation to its gateway.

## Corrective Action
Removed the temporary ACL from the Finance interface and deleted ACL 101.

```cisco
configure terminal
interface FastEthernet0/0.20
no ip access-group 101 in
exit
no access-list 101
end
```

## Validation
- Removed ACL 101 from the Finance interface.
- Verified that the original NAT ACL 10 remained intact.
- Restored Finance workstation connectivity.

## Final Status
**Resolved** – ACL misconfiguration corrected and connectivity restored.

## Learning Outcome
Learned how extended ACL rules control network traffic and how to identify blocked traffic using ACL match counters and interface inspection commands.

