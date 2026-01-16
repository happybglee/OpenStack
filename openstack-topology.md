# OpenStack Caracal 클러스터 구성도

## 전체 아키텍처

```mermaid
graph TB
    subgraph Internet["외부 네트워크"]
        EXT[Internet Gateway]
    end
    
    subgraph Management["Management Network<br/>172.20.11.0/24"]
        direction TB
        CONT1[cont-node01<br/>172.20.11.11<br/>Controller + Network]
        CONT2[cont-node02<br/>172.20.11.12<br/>Controller + Network]
        CONT3[cont-node03<br/>172.20.11.13<br/>Controller + Network]
        COMP1[comp-node01<br/>172.20.11.21<br/>Compute]
    end
    
    subgraph Storage["Ceph Storage Cluster"]
        direction LR
        MVM1[mvm01<br/>MON + OSD]
        MVM2[mvm02<br/>MON + OSD]
        MVM3[mvm03<br/>MON + OSD]
        DVM[dvm<br/>Deploy]
    end
    
    subgraph Network["Network Infrastructure"]
        direction TB
        SW1[switch01<br/>MikroTik<br/>Management + Tunnel]
        SW2[switch02<br/>MikroTik<br/>Provider + Data]
    end
    
    %% 연결
    CONT1 <--> SW1
    CONT2 <--> SW1
    CONT3 <--> SW1
    COMP1 <--> SW2
    SW1 <--> SW2
    SW2 <--> EXT
    
    MVM1 <--> Storage
    MVM2 <--> Storage
    MVM3 <--> Storage
    
    Storage -.Ceph Network.-> CONT1
    Storage -.Ceph Network.-> CONT2
    Storage -.Ceph Network.-> CONT3
    Storage -.Ceph Network.-> COMP1
    
    style CONT1 fill:#e1f5ff
    style CONT2 fill:#e1f5ff
    style CONT3 fill:#e1f5ff
    style COMP1 fill:#fff4e6
    style MVM1 fill:#f3e5f5
    style MVM2 fill:#f3e5f5
    style MVM3 fill:#f3e5f5
    style SW1 fill:#e8f5e9
    style SW2 fill:#e8f5e9
```

## OpenStack 서비스 배치

```mermaid
graph LR
    subgraph Controller_Services["Controller Nodes (HA)"]
        direction TB
        API[API Services<br/>Keystone, Nova, Neutron<br/>Glance, Cinder, Heat]
        DB[(MariaDB<br/>Galera Cluster)]
        MQ[RabbitMQ<br/>Cluster]
        MEMCACHE[Memcached]
    end
    
    subgraph Network_Services["Network Node (Active/Standby)"]
        direction TB
        L3[L3 Agent<br/>DVR]
        DHCP[DHCP Agent]
        META[Metadata Agent]
        BGP[BGP Speaker<br/>Dynamic Routing]
        LBAAS[Octavia<br/>Load Balancer]
        SFC[SFC Agent<br/>Service Chaining]
    end
    
    subgraph Compute_Services["Compute Node"]
        direction TB
        NOVA_COMP[Nova Compute<br/>Libvirt/KVM]
        OVS[OVS Agent<br/>ML2/OVS]
        L3_DVR[L3 Agent<br/>DVR Mode]
    end
    
    subgraph Storage_Backend["Ceph Storage"]
        direction TB
        RBD[RBD<br/>Block Storage]
        RADOSGW[RadosGW<br/>Object Storage]
        CEPHFS[CephFS<br/>File System]
    end
    
    API --> DB
    API --> MQ
    API --> MEMCACHE
    
    Network_Services --> MQ
    Compute_Services --> MQ
    
    NOVA_COMP --> RBD
    API --> RBD
    
    style API fill:#4fc3f7
    style DB fill:#ef5350
    style MQ fill:#ffa726
    style RBD fill:#ab47bc
```

## 네트워크 플로우 (Provider Network + VXLAN)

```mermaid
graph TB
    subgraph External["External Network<br/>Provider VLAN"]
        EXT_NET[Provider Network<br/>VLAN 100]
    end
    
    subgraph Tenant_Networks["Tenant Networks<br/>VXLAN Overlay"]
        direction LR
        VXLAN1[Tenant Net 1<br/>VNI 1001]
        VXLAN2[Tenant Net 2<br/>VNI 1002]
    end
    
    subgraph OVS_Bridge["OVS Bridges"]
        direction TB
        BR_INT[br-int<br/>Integration Bridge]
        BR_TUN[br-tun<br/>Tunnel Bridge]
        BR_EXT[br-ex<br/>External Bridge]
    end
    
    subgraph VMs["Virtual Machines"]
        direction LR
        VM1[VM1<br/>10.0.1.10]
        VM2[VM2<br/>10.0.1.11]
        VM3[VM3<br/>10.0.2.10]
    end
    
    VM1 --> BR_INT
    VM2 --> BR_INT
    VM3 --> BR_INT
    
    BR_INT --> BR_TUN
    BR_INT --> BR_EXT
    
    BR_TUN --> VXLAN1
    BR_TUN --> VXLAN2
    
    BR_EXT --> EXT_NET
    
    style BR_INT fill:#81c784
    style BR_TUN fill:#64b5f6
    style BR_EXT fill:#ffb74d
    style EXT_NET fill:#e57373
```

## BGP Dynamic Routing 구조

```mermaid
graph LR
    subgraph OpenStack_Neutron["OpenStack Neutron"]
        direction TB
        BGP_SPEAKER[BGP Speaker<br/>ASN 64512]
        L3_AGENT[L3 Agent<br/>Router Gateway]
        FIP[Floating IP Pool<br/>192.168.100.0/24]
    end
    
    subgraph Physical_Router["Physical Router<br/>MikroTik"]
        BGP_PEER[BGP Peer<br/>ASN 65000]
        ROUTING[Routing Table]
    end
    
    subgraph External["External Network"]
        INTERNET[Internet]
    end
    
    L3_AGENT --> BGP_SPEAKER
    FIP --> BGP_SPEAKER
    
    BGP_SPEAKER -->|BGP Peering<br/>Route Advertisement| BGP_PEER
    BGP_PEER --> ROUTING
    ROUTING --> INTERNET
    
    style BGP_SPEAKER fill:#4fc3f7
    style BGP_PEER fill:#66bb6a
    style L3_AGENT fill:#ffa726
```

## Ceph Storage 아키텍처

```mermaid
graph TB
    subgraph OpenStack_Integration["OpenStack Services"]
        direction LR
        GLANCE[Glance<br/>Image Storage]
        CINDER[Cinder<br/>Volume Storage]
        NOVA[Nova<br/>Ephemeral Disk]
    end
    
    subgraph Ceph_Cluster["Ceph Cluster (3 Nodes)"]
        direction TB
        MON[MON Services<br/>mvm01, mvm02, mvm03]
        MGR[MGR Services]
        
        subgraph Storage_Pools["Storage Pools"]
            IMAGES[images pool<br/>Replicated 3x]
            VOLUMES[volumes pool<br/>Replicated 3x]
            VMS[vms pool<br/>Erasure Coded]
        end
        
        subgraph OSDs["OSDs"]
            OSD1[OSD.0 - OSD.11<br/>mvm01: 4 OSDs]
            OSD2[OSD.12 - OSD.23<br/>mvm02: 4 OSDs]
            OSD3[OSD.24 - OSD.35<br/>mvm03: 4 OSDs]
        end
    end
    
    GLANCE -->|RBD| IMAGES
    CINDER -->|RBD| VOLUMES
    NOVA -->|RBD| VMS
    
    MON --> Storage_Pools
    MGR --> Storage_Pools
    Storage_Pools --> OSDs
    
    style GLANCE fill:#4fc3f7
    style CINDER fill:#66bb6a
    style NOVA fill:#ffa726
    style MON fill:#ab47bc
    style IMAGES fill:#f48fb1
    style VOLUMES fill:#ce93d8
    style VMS fill:#90caf9
```

## Service Function Chaining (SFC)

```mermaid
graph LR
    subgraph Client["Client VM"]
        C[VM Client<br/>10.0.1.10]
    end
    
    subgraph SFC_Chain["Service Chain"]
        direction LR
        FW[OpnSense Firewall<br/>NFV Instance]
        IDS[IDS/IPS<br/>NFV Instance]
    end
    
    subgraph Server["Server VM"]
        S[VM Server<br/>10.0.2.10]
    end
    
    subgraph Neutron_SFC["Neutron SFC Control"]
        FC[Flow Classifier<br/>Match: HTTP]
        PC[Port Chain<br/>FW → IDS]
    end
    
    C -->|HTTP Traffic| FC
    FC -->|Classify| FW
    FW -->|Inspect| IDS
    IDS -->|Forward| S
    
    PC -.Control.-> FW
    PC -.Control.-> IDS
    
    style C fill:#e1f5ff
    style FW fill:#ffb74d
    style IDS fill:#ffa726
    style S fill:#a5d6a7
    style FC fill:#4fc3f7
```

---

## 주요 사양

### Controller Nodes (3대)
- **CPU**: Intel Xeon (가상화 지원)
- **RAM**: 32GB+
- **Network**: 2x 10GbE (Management + Tunnel)
- **Role**: API, Scheduler, Database, Message Queue

### Compute Node (1대)
- **CPU**: Intel Xeon with VT-x/AMD-V
- **RAM**: 64GB+
- **Network**: 2x 10GbE (Data + Tunnel)
- **Hypervisor**: KVM/QEMU

### Storage Nodes (3대 - Ceph)
- **CPU**: 4+ cores
- **RAM**: 16GB+
- **OSD**: 4 disks per node (12 total)
- **Network**: 10GbE Ceph public/cluster network
- **Performance**: 86K IOPS

### Network Infrastructure
- **Switch**: MikroTik (LACP, VLAN support)
- **ISL**: 80Gbps between switches
- **VLANs**: Management, Tunnel, Provider, Storage

---

## 소프트웨어 스택

- **OpenStack**: Caracal (2024.1)
- **Distribution**: Contrabass on Rocky Linux 9.7
- **Ceph**: Reef (18.x)
- **Hypervisor**: QEMU/KVM + Libvirt
- **SDN**: ML2/OVS with DVR
- **Database**: MariaDB Galera Cluster
- **Message Queue**: RabbitMQ Cluster
- **HA**: Pacemaker + Corosync
