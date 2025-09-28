# Implementation Guide

## Advanced OSPF with Inter-VLAN Routing Project

### Prerequisites

#### Software Requirements
- **GNS3**: Version 2.2.x or later
- **Cisco IOS**: Router and switch images
- **VPCS**: Virtual PC Simulator for end devices

#### Hardware Recommendations
- **RAM**: Minimum 8GB (16GB recommended)
- **CPU**: Multi-core processor (4+ cores recommended)
- **Storage**: 10GB free space for project files

### Step-by-Step Implementation

#### Phase 1: Network Topology Setup

1. **Add Network Devices**
   ```
   - 4 × Cisco Routers (7200 series recommended)
   - 3 × Multilayer Switches (3725 with NM-16ESW module)
   - 6 × VPCS instances for end devices
   ```

2. **Device Naming Convention**
   ```
   Routers: R1, R2, R3, R4
   Switches: MLS-1, MLS-2, MLS-3
   End Devices: PC1, PC2, PC3, PC4, PC5, PC6
   ```

3. **Physical Connections**
   ```
   R1-Fa0/0 ↔ R2-Fa0/0 (12.1.0.0/24)
   R1-Fa0/1 ↔ R3-Fa0/0 (13.1.0.0/24)
   R2-Eth1/0 ↔ R3-Eth1/0 (23.1.0.0/24)
   R2-Eth1/1 ↔ R4-Fa0/0 (24.1.0.0/24)
   R4-Eth1/1 ↔ MLS-3-Gi0/0 (150.1.1.0/24)
   MLS-1-Gi0/1 ↔ MLS-2-Gi0/1 (Trunk)
   MLS-1-Gi0/0 ↔ MLS-3-Gi0/0 (Trunk)
   ```

#### Phase 2: Basic IP Configuration

1. **Router Interface Configuration**
   ```cisco
   ! Example for R1
   interface FastEthernet0/0
    ip address 12.1.0.1 255.255.255.0
    no shutdown
   
   interface FastEthernet0/1
    ip address 13.1.0.1 255.255.255.0
    no shutdown
   ```

2. **Switch VLAN Configuration**
   ```cisco
   ! Create VLANs on all switches
   vlan 50
    name Accounts
   vlan 100
    name HR
   vlan 150
    name Marketing
   vlan 160
    name Engineering
   vlan 170
    name Sales
   vlan 180
    name IT
   ```

#### Phase 3: OSPF Implementation

1. **Enable OSPF on Routers**
   ```cisco
   ! Example for R1
   router ospf 1
    router-id 1.1.1.1
    network 12.1.0.0 0.0.0.255 area 0
    network 13.1.0.0 0.0.0.255 area 0
   ```

2. **Verify OSPF Adjacencies**
   ```cisco
   show ip ospf neighbor
   show ip ospf database
   show ip route ospf
   ```

#### Phase 4: VLAN and Trunk Configuration

1. **Configure Trunk Ports**
   ```cisco
   ! On interconnecting switch ports
   interface GigabitEthernet0/1
    switchport mode trunk
    switchport trunk allowed vlan 1-4094
   ```

2. **Configure Access Ports**
   ```cisco
   ! Example: PC1 connected to VLAN 50
   interface GigabitEthernet1/1
    switchport mode access
    switchport access vlan 50
   ```

3. **Configure SVI Interfaces**
   ```cisco
   ! On MLS-1 for Inter-VLAN routing
   interface Vlan50
    ip address 50.1.1.254 255.255.255.0
    no shutdown
   
   ip routing
   ```

#### Phase 5: End Device Configuration

1. **Configure VPCS Devices**
   ```
   ! PC1 (VLAN 50 - Accounts)
   PC1> ip 50.1.1.1 255.255.255.0 50.1.1.254
   
   ! PC2 (VLAN 100 - HR)
   PC2> ip 100.1.1.1 255.255.255.0 100.1.1.254
   ```

#### Phase 6: Testing and Verification

1. **Connectivity Tests**
   ```
   ! Test intra-VLAN connectivity
   PC1> ping 50.1.1.254
   
   ! Test inter-VLAN connectivity
   PC1> ping 100.1.1.1
   
   ! Test cross-subnet routing
   PC1> ping 12.1.0.1
   ```

2. **Routing Verification**
   ```cisco
   show ip route
   show ip protocols
   show vlan brief
   show interfaces trunk
   ```

### Troubleshooting Common Issues

#### OSPF Issues

1. **No OSPF Neighbors**
   ```cisco
   ! Check interface status
   show ip interface brief
   
   ! Verify OSPF configuration
   show ip ospf interface
   
   ! Check area configuration
   show run | section router ospf
   ```

2. **Missing Routes**
   ```cisco
   ! Verify network statements
   show ip protocols
   
   ! Check OSPF database
   show ip ospf database
   
   ! Debug OSPF (use carefully)
   debug ip ospf adj
   ```

#### VLAN Issues

1. **Inter-VLAN Communication Failure**
   ```cisco
   ! Check SVI configuration
   show ip interface brief
   
   ! Verify IP routing
   show ip route connected
   
   ! Check VLAN assignments
   show vlan brief
   show interfaces switchport
   ```

2. **Trunk Port Issues**
   ```cisco
   ! Verify trunk configuration
   show interfaces trunk
   
   ! Check for duplex mismatches
   show interfaces status
   
   ! Verify allowed VLANs
   show interfaces gi0/1 switchport
   ```

### Performance Optimization

#### OSPF Tuning

1. **Adjust Hello and Dead Timers**
   ```cisco
   interface FastEthernet0/0
    ip ospf hello-interval 5
    ip ospf dead-interval 20
   ```

2. **Configure OSPF Priorities**
   ```cisco
   interface FastEthernet0/0
    ip ospf priority 100
   ```

#### VLAN Optimization

1. **Prune Unnecessary VLANs**
   ```cisco
   interface GigabitEthernet0/1
    switchport trunk allowed vlan 50,100,150,160,170,180
   ```

2. **Configure Native VLAN**
   ```cisco
   interface GigabitEthernet0/1
    switchport trunk native vlan 999
   ```

### Security Considerations

1. **OSPF Authentication**
   ```cisco
   interface FastEthernet0/0
    ip ospf message-digest-key 1 md5 YourSecretKey
   
   router ospf 1
    area 0 authentication message-digest
   ```

2. **VLAN Security**
   ```cisco
   ! Disable unused ports
   interface range gi1/3-24
    shutdown
    switchport access vlan 999
   ```

### Documentation Best Practices

1. **Maintain Configuration Backups**
   ```cisco
   show running-config > backup-R1-config.txt
   ```

2. **Document Changes**
   - Keep a change log
   - Document IP addressing schemes
   - Maintain network diagrams
   - Record testing procedures

### Conclusion

This implementation guide provides a comprehensive approach to building an advanced OSPF network with Inter-VLAN routing capabilities. Following these steps systematically will ensure a successful deployment with proper testing and verification at each phase.

### Next Steps

1. **Advanced Features**
   - Implement OSPF areas (multi-area design)
   - Add route summarization
   - Configure OSPF stub areas

2. **Redundancy**
   - Add backup links
   - Implement STP for switch redundancy
   - Configure HSRP for gateway redundancy

3. **Monitoring**
   - Implement SNMP monitoring
   - Set up syslog servers
   - Configure network management tools
