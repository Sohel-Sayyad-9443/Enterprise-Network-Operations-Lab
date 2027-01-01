# INC-007 – NAT Translation Failure

## Incident Overview
Simulated a NAT configuration failure on the SOHO network to investigate internet connectivity loss from internal VLAN clients.

## Symptoms
- Internal VLAN clients could not access the internet.
- Ping to 8.8.8.8 timed out.
- No active NAT translations were present.

## Troubleshooting
Commands used:
```cisco
show ip nat translations
show ip nat statistics
show access-lists 10
show running-config | include ip nat
```

## Root Cause
The NAT overload configuration was temporarily removed from the router, preventing internal VLAN traffic from being translated to the outside interface.

## Resolution
Restored the NAT overload configuration:
```cisco
configure terminal
ip nat inside source list 10 interface FastEthernet2/0 overload
end
```

## Validation
- Internet connectivity was restored.
- Ping to 8.8.8.8 worked successfully.
- NAT overload configuration was restored.

## Lessons Learned
- Verify NAT inside and outside interface assignments.
- Check NAT translations and statistics during troubleshooting.
- Validate internet connectivity after restoring NAT configuration.
