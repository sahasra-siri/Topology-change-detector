# SDN-Based Topology Change Detection

**Course:** UE24CS252B — Computer Networks  
**Project Title:** Topology Change Detection using SDN  
**Controller:** POX  
**Protocol:** OpenFlow 1.0  
**Emulator:** Mininet  

---

## Student Information

- **Name:** Meda Sahasra Siri  
- **SRN:** PES1UG24CS267  

---

## Problem Overview

In traditional networking systems, detecting topology changes such as link failures or port updates is not straightforward due to distributed control. Software Defined Networking (SDN) addresses this limitation by introducing a centralized controller that can monitor and manage the network efficiently.

**Objective:** To design a system that detects topology changes (link/port events) in real time and updates network behavior accordingly.

---

## Project Objectives

- Dynamically identify topology changes  
- Monitor switch and port events using OpenFlow  
- Implement match-action based flow rules  
- Handle PacketIn events efficiently  
- Demonstrate functionality using Mininet  

---

## Network Topology

```
h1 --- s1 --- s2 --- h3
       |
       h2
```

- Hosts: h1, h2, h3  
- Switches: s1, s2  
- Controller: POX  

---

## SDN / OpenFlow Design

### Controller Logic

- When a switch connects, the controller logs the connection  
- On receiving a PacketIn event:
  - Packet is initially flooded  
  - A flow rule is installed in the switch  
- For known flows:
  - Packets are forwarded based on installed rules  
- PortStatus events are used to detect topology changes  

---

## Project Structure

```
SDN-Topology-Change-Detector/
├── topology/
│   └── mytopo.py
├── controller/
│   └── topology_controller.py
├── screenshots/
│   ├── pingall.png
│   ├── iperf.png
│   ├── flow_table.png
│   ├── controller_logs.png
│   ├── topology_change.png
└── README.md
```

---

## Setup and Execution

### Step 1 — Install Mininet

```bash
sudo apt update
sudo apt install mininet -y
```

---

### Step 2 — Run POX Controller

```bash
cd ~/pox
./pox.py controller.topology_controller
```

---

### Step 3 — Run Custom Topology

```bash
sudo mn --custom topology/mytopo.py --topo mytopo --controller=remote
```

---

## Testing Commands

```
pingall
sh ovs-ofctl dump-flows s1
h1 ping -c 3 h2
h3 iperf -s &
h1 iperf -c h3 -t 20
```

---

## Proof of Execution

### Connectivity Test
- Verified using `pingall` with zero packet loss  

### Throughput Test
- Measured using `iperf`  

### Flow Table
- OpenFlow rules observed in switch flow tables  

### Controller Logs
- Shows PacketIn handling and flow installation  

### Topology Change Detection
- Port status changes successfully detected  

---

## Performance Analysis

- Stable connectivity with no packet loss  
- Throughput evaluated using iperf  
- Flow rules reduce controller workload after installation  
- Efficient detection and handling of topology changes  

---

## Proof of Execution

### Controller Logs (Switch Connection & Packet Events)

![Controller Logs](screenshots/controller_logs.png)

---

### Flow Table (OpenFlow Rules in Switch)

![Flow Table](screenshots/flow_table.png)

---

### Throughput Test (iperf Result)

![Iperf Output](screenshots/iperf.png)

---

### Connectivity Test (pingall)

![Ping Test](screenshots/pingall.png)

---

### Topology Change Detection

![Topology Change](screenshots/topology_change.png)

---

## Key Concepts Demonstrated

- Controller–switch communication in SDN  
- Handling PacketIn events  
- Flow rule installation using match-action paradigm  
- Detecting topology changes using PortStatus events  
- Dynamic network behavior in SDN  

---

## Conclusion

The project successfully demonstrates real-time topology change detection using OpenFlow PortStatus events. The centralized SDN controller adapts to network changes dynamically, highlighting the flexibility and efficiency of SDN.

---

## References

- Mininet Documentation  
- POX Controller Documentation  
- OpenFlow Specification  
