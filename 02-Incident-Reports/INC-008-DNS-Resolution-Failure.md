# INC-008 – DNS Resolution Failure

## Incident Overview
Simulated and troubleshot a DNS resolution issue affecting VLAN 10 clients in the SOHO network.

## Symptoms
- Internet connectivity through IP addressing was working.
- Domain name resolution failed.
- Ping to 8.8.8.8 succeeded.
- Ping to google.com initially failed.

## Troubleshooting
Commands used:
```text
show ip
ping 8.8.8.8
ping google.com
ip dhcp -r
ip dhcp
```

Cisco IOS:
```cisco
show running-config | section ip dhcp pool
show ip dhcp binding
```

## Root Cause
The Admin DHCP pool was advertising an unavailable DNS server address (192.168.1.10).

## Resolution
Updated the Admin DHCP pool to advertise Google's public DNS resolver:
```cisco
configure terminal
ip dhcp pool Admin
no dns-server 192.168.1.10
dns-server 8.8.8.8
end
```

Renewed the DHCP lease on the VLAN 10 client.

## Validation
- DHCP client received DNS server 8.8.8.8.
- Ping to 8.8.8.8 succeeded.
- google.com resolved successfully.
- Ping to the resolved IP address succeeded.

## Lessons Learned
- Verify DNS server availability and configuration.
- Check DHCP-provided DNS settings.
- Distinguish IP connectivity failures from DNS resolution failures.
- Validate name resolution after correcting DHCP settings.
:::
