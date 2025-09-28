# Advanced OSPF with Inter-VLAN Routing Implementation

## Project Overview

This project demonstrates the implementation of **OSPF (Open Shortest Path First)** routing protocol with **Inter-VLAN** communication using **GNS3** network simulation software. The project showcases advanced networking concepts including multi-layer switching, VLAN segmentation, trunk configurations, and comprehensive connectivity testing.

## 🏗️ Network Topology

### Network Architecture
- **4 Cisco Routers** (R1, R2, R3, R4) running OSPF
- **3 Multilayer Switches** (MLS-1, MLS-2, MLS-3) with VLAN capabilities
- **6 End Devices** (PC1-PC6) distributed across different VLANs
- **Multiple Subnets** with /24 addressing scheme

### Key Network Segments
- **Management Network**: 12.1.0.0/24
- **Inter-Router Links**: 13.1.0.0/24, 23.1.0.0/24, 24.1.0.0/24
- **VLAN Subnets**: 
  - VLAN 50 (Accounts): 50.1.1.0/24
  - VLAN 100 (HR): 100.1.1.0/24
  - VLAN 150 (Marketing): 150.1.1.0/24
  - VLAN 160 (Engineering): 160.1.1.0/24
  - VLAN 170 (Sales): 170.1.1.0/24
  - VLAN 180 (IT): 180.1.1.0/24

## 🔧 Technical Implementation

### OSPF Configuration
- **Single Area Design** (Area 0)
- **Router ID Configuration** on all routers
- **Network Advertisement** for all connected subnets
- **Automatic Route Learning** and redistribution

### VLAN Implementation
- **Multiple VLANs** for departmental segmentation
- **Trunk Ports** configured between switches
- **Access Ports** for end device connectivity
- **Inter-VLAN Routing** via multilayer switches

### Key Features
- ✅ **OSPF Neighbor Relationships** established
- ✅ **LSA (Link State Advertisement)** propagation
- ✅ **Routing Table Population** via OSPF
- ✅ **Inter-VLAN Communication** working
- ✅ **Trunk Port Configuration** successful
- ✅ **End-to-End Connectivity** verified

## 📊 Testing Results

### Connectivity Tests Performed
1. **Intra-VLAN Communication**: ✅ Successful
2. **Inter-VLAN Communication**: ✅ Successful  
3. **Cross-Subnet Routing**: ✅ Successful
4. **OSPF Route Learning**: ✅ Successful
5. **Trunk Port Functionality**: ✅ Successful

### Ping Test Results
- PC1 → PC2: ✅ Success (Intra-VLAN)
- PC1 → PC4: ✅ Success (Inter-VLAN)
- PC3 → PC5: ✅ Success (Cross-subnet)
- PC6 → PC2: ✅ Success (Multi-hop routing)

## 🛠️ Configuration Files

All device configurations are documented in the `/configs` directory:
- Router configurations (R1-R4)
- Switch configurations (MLS-1, MLS-2, MLS-3)
- VLAN database configurations
- OSPF network statements

## 📈 Network Analysis

### Routing Protocol Behavior
- **OSPF Hello Intervals**: Default 10 seconds
- **Dead Intervals**: Default 40 seconds
- **LSA Types**: Type 1 (Router LSA), Type 2 (Network LSA)
- **Administrative Distance**: 110 (OSPF default)

### Performance Metrics
- **Convergence Time**: < 5 seconds
- **Ping Response Times**: 30-70ms average
- **Route Propagation**: Immediate via OSPF

## 🔍 Troubleshooting Guide

### Common Commands Used
```cisco
# OSPF Verification
show ip route ospf
show ip protocols
show ip ospf neighbor
show ip ospf database

# VLAN Verification
show vlan brief
show interfaces trunk
show ip interface brief

# Connectivity Testing
ping [destination-ip]
traceroute [destination-ip]
```

### Key Troubleshooting Steps
1. Verify OSPF neighbor adjacencies
2. Check VLAN configurations and trunk ports
3. Validate IP addressing and subnet masks
4. Confirm routing table entries
5. Test layer 2 and layer 3 connectivity

## 🎯 Learning Objectives Achieved

- [x] **OSPF Implementation**: Single area OSPF configuration
- [x] **Inter-VLAN Routing**: Layer 3 switching concepts
- [x] **Network Segmentation**: VLAN design and implementation
- [x] **Trunk Configuration**: 802.1Q VLAN tagging
- [x] **Routing Protocols**: Dynamic routing with OSPF
- [x] **Network Testing**: Comprehensive connectivity verification
- [x] **Troubleshooting**: Network diagnostics and problem resolution

## 📚 Technologies Used

- **GNS3**: Network simulation platform
- **Cisco IOS**: Router and switch operating system
- **OSPF**: Open Shortest Path First routing protocol
- **VLANs**: Virtual Local Area Networks
- **802.1Q**: VLAN tagging protocol
- **Layer 3 Switching**: Inter-VLAN routing

## 🚀 Project Outcomes

This project successfully demonstrates:
1. **Advanced routing concepts** with OSPF implementation
2. **Network segmentation** using VLANs for security and organization
3. **Inter-VLAN communication** enabling cross-departmental connectivity
4. **Scalable network design** supporting multiple departments
5. **Comprehensive testing methodology** ensuring network reliability

## 📁 Repository Structure

```
├── README.md
├── configs/
│   ├── routers/
│   │   ├── R1-config.txt
│   │   ├── R2-config.txt
│   │   ├── R3-config.txt
│   │   └── R4-config.txt
│   └── switches/
│       ├── MLS1-config.txt
│       ├── MLS2-config.txt
│       └── MLS3-config.txt
├── topology/
│   ├── network-diagram.png
│   ├── addressing-scheme.md
│   └── ospf-areas.md
├── testing/
│   ├── ping-results.txt
│   ├── routing-tables.txt
│   └── ospf-database.txt
└── documentation/
    ├── implementation-guide.md
    ├── troubleshooting.md
    └── lessons-learned.md
```

---

**Developed by**: Nikhil Kapse  
**Field**: Cybersecurity & Network Engineering  
**Tools**: GNS3, Cisco IOS  
**Date**: September 2025  