
# IP Addressing Table

## VLAN Networks

| VLAN | Department | Network | Gateway |
|---|---|---|---|
| 10 | Admin | 192.168.1.0/26 | 192.168.1.1 |
| 20 | Finance | 192.168.1.64/26 | 192.168.1.65 |
| 30 | CS/Reception | 192.168.1.128/26 | 192.168.1.129 |

## Network Devices

| Device | Interface / Purpose | IP Address |
|---|---|---|
| R1 | VLAN 10 Gateway | 192.168.1.1 |
| R1 | VLAN 20 Gateway | 192.168.1.65 |
| R1 | VLAN 30 Gateway | 192.168.1.129 |
| R1 | Monitoring Network | 192.168.229.250 |
| SW1 | Management VLAN 10 | 192.168.1.3 |
| Zabbix Server | Monitoring Server | 192.168.229.133 |

## Notes

- Subnet mask for VLAN networks: 255.255.255.192
- Inter-VLAN routing: Router-on-a-Stick
- DHCP server: R1
- Network monitoring: Zabbix using SNMP
