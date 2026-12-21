# Network Services Configuration

## 1. Dynamic Host Configuration Protocol (DHCP)

DHCP was configured on Router1 to automatically assign network settings to client devices.

### DHCP Configuration

Five DHCP pools were created:

| Pool | Network | Default Gateway |
|---|---|---|
| ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| HR | 192.168.20.0/24 | 192.168.20.1 |
| FINANCE | 192.168.30.0/24 | 192.168.30.1 |
| IT | 192.168.40.0/24 | 192.168.40.1 |
| SERVERS | 192.168.50.0/24 | 192.168.50.1 |

Addresses from .1 to .20 in each subnet were excluded from DHCP allocation to reserve addresses for gateways and static devices.

### DHCP Testing

All eight client PCs successfully received IP addresses automatically.

| Department | Assigned IP Addresses |
|---|---|
| Administration | 192.168.10.21, 192.168.10.22 |
| HR | 192.168.20.21, 192.168.20.22 |
| Finance | 192.168.30.21, 192.168.30.22 |
| IT | 192.168.40.21, 192.168.40.22 |

## 2. Domain Name System (DNS)

DNS was enabled on Server0.

- DNS Server IP: 192.168.50.10
- Domain name: server.nexora.local
- Record type: A Record
- Resolved IP: 192.168.50.10

The DNS server address was also configured in all four client DHCP pools.

### DNS Testing

The command `ping server.nexora.local` was executed from PC0.

Result:
- Hostname successfully resolved.
- IP address resolved to 192.168.50.10.
- Four replies received with zero packet loss.

## 3. Conclusion

DHCP and DNS were successfully implemented and tested. DHCP automates IP address allocation, while DNS enables devices to access the server using a domain name instead of remembering its IP address.