# INC-004 – DHCP Allocation Failure

## Incident Summary
A Finance workstation failed to obtain an IP address from the DHCP server due to an exhausted DHCP address pool.

## Impact
New Finance department clients could not obtain IP configuration automatically, affecting network connectivity.

## Troubleshooting

**Commands used:**
```cisco
show ip dhcp pool Finance
show ip dhcp binding
show ip dhcp server statistics
show running-config | include ip dhcp excluded-address
```

## Findings
- Finance DHCP pool had no available client addresses.
- DHCP Discover messages reached the router.
- The router did not send additional DHCP Offers.
- The Finance address range was temporarily excluded.

## Root Cause
An incorrect DHCP excluded-address range prevented the Finance pool from allocating addresses.

## Corrective Action
Removed the temporary exclusion:

```cisco
configure terminal
no ip dhcp excluded-address 192.168.1.66 192.168.1.126
end
```

## Validation
- DHCP Offers and ACKs resumed.
- Finance pool showed one leased address.
- DHCP automatic bindings increased to five.
- Finance DHCP allocation was restored.

## Final Status
**Resolved** – DHCP address allocation successfully restored.

## Learning Outcome
Learned how DHCP excluded-address configurations affect address availability and how to troubleshoot DHCP allocation using server statistics, pools and bindings.
