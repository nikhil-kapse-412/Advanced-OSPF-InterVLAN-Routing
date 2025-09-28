# Network Addressing Scheme

## Advanced OSPF with Inter-VLAN Routing Project

### Router Interfaces

| Device | Interface | IP Address | Subnet Mask | Network |
|--------|-----------|------------|-------------|----------|
| R1 | Fa0/0 | 12.1.0.1 | 255.255.255.0 | 12.1.0.0/24 |
| R1 | Fa0/1 | 13.1.0.1 | 255.255.255.0 | 13.1.0.0/24 |
| R2 | Fa0/0 | 12.1.0.2 | 255.255.255.0 | 12.1.0.0/24 |
| R2 | Eth1/0 | 23.1.0.2 | 255.255.255.0 | 23.1.0.0/24 |
| R2 | Eth1/1 | 24.1.0.2 | 255.255.255.0 | 24.1.0.0/24 |
| R3 | Fa0/0 | 13.1.0.2 | 255.255.255.0 | 13.1.0.0/24 |
| R3 | Eth1/0 | 23.1.0.1 | 255.255.255.0 | 23.1.0.0/24 |
| R4 | Fa0/0 | 24.1.0.1 | 255.255.255.0 | 24.1.0.0/24 |
| R4 | Eth1/1 | 150.1.1.254 | 255.255.255.0 | 150.1.1.0/24 |

### VLAN Configuration

| VLAN ID | VLAN Name | Network | Gateway | Department |
|---------|-----------|---------|---------|------------|
| 50 | Accounts | 50.1.1.0/24 | 50.1.1.254 | Accounts |
| 100 | HR | 100.1.1.0/24 | 100.1.1.254 | Human Resources |
| 150 | Marketing | 150.1.1.0/24 | 150.1.1.254 | Marketing |
| 160 | Engineering | 160.1.1.0/24 | 160.1.1.254 | Engineering |
| 170 | Sales | 170.1.1.0/24 | 170.1.1.254 | Sales |
| 180 | IT | 180.1.1.0/24 | 180.1.1.254 | Information Technology |

### End Device Configuration

| Device | IP Address | Subnet Mask | Gateway | VLAN | Department |
|--------|------------|-------------|---------|------|------------|
| PC1 | 50.1.1.1 | 255.255.255.0 | 50.1.1.254 | 50 | Accounts |
| PC2 | 100.1.1.1 | 255.255.255.0 | 100.1.1.254 | 100 | HR |
| PC3 | 170.1.1.1 | 255.255.255.0 | 170.1.1.254 | 170 | Sales |
| PC4 | 180.1.1.1 | 255.255.255.0 | 180.1.1.254 | 180 | IT |
| PC5 | 150.1.1.1 | 255.255.255.0 | 150.1.1.254 | 150 | Marketing |
| PC6 | 160.1.1.1 | 255.255.255.0 | 160.1.1.254 | 160 | Engineering |

### OSPF Areas

| Area | Area Type | Networks Included |
|------|-----------|------------------|
| 0 | Backbone | All router-to-router links |
| | | 12.1.0.0/24, 13.1.0.0/24 |
| | | 23.1.0.0/24, 24.1.0.0/24 |
| | | 150.1.1.0/24 |

### Network Summary

- **Total Subnets**: 10
- **Router-to-Router Links**: 4
- **VLAN Subnets**: 6
- **Total IP Addresses**: 2,560 (10 × 256)
- **Usable IP Addresses**: 2,530 (excluding network and broadcast)
- **OSPF Area**: Single Area 0 (Backbone)
- **Routing Protocol**: OSPF v2
- **VLAN Trunking**: 802.1Q
- **Inter-VLAN Routing**: Layer 3 switching on MLS devices
