# NETWORK DESIGN REPORT  
## Bus Topology Implementation Using Cisco Packet Tracer  
### 6 End Devices  

---

# 1. Introduction  

This report documents the design, configuration, and analysis of a Local Area Network (LAN) utilizing a Bus Topology. The network consists of six end devices (PCs) connected through a central shared communication line, simulating a shared-medium network environment using Cisco Packet Tracer.  

Bus topology is one of the earliest and simplest forms of network design. In this topology, all devices share a single communication channel called the backbone cable. Data transmitted by any device travels in both directions along the bus and is received by all devices, but only the intended recipient processes it.  

---

# 2. What is Bus Topology?  

A Bus Topology is a type of network architecture where:  

- All devices (nodes) are connected to a single central cable called the backbone  
- Data is transmitted in both directions along the cable  
- Terminators are placed at both ends of the cable to prevent signal reflection  
- Only one device can transmit data at a time to avoid collisions  
<img width="390" height="352" alt="Screenshot 2026-05-12 174123" src="https://github.com/user-attachments/assets/0ec1a906-5909-4b9c-84b7-deaed8dd5976" />

---

# 3. Logical Network Topology  

The following describes the logical connection of 6 PCs arranged in a bus structure using a series of hubs/switches to form the bus backbone. All devices are placed on the same logical network segment (192.168.1.0/24).  

All PCs reside on the same broadcast domain, sharing the 192.168.1.0/24 subnet with a common default gateway of 192.168.1.254.  
<img width="755" height="315" alt="image" src="https://github.com/user-attachments/assets/a755aaf3-b17b-4dff-a5a9-85b8057424fc" />

---

# 4. Network Configuration — IP Addressing Table  

| Device Name | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| PC1 | 192.168.1.2 | 255.255.255.0 | 192.168.1.254 |
| PC2 | 192.168.1.3 | 255.255.255.0 | 192.168.1.254 |
| PC3 | 192.168.1.4 | 255.255.255.0 | 192.168.1.254 |
| PC4 | 192.168.1.5 | 255.255.255.0 | 192.168.1.254 |
| PC5 | 192.168.1.6 | 255.255.255.0 | 192.168.1.254 |

**Network Address:** 192.168.1.0  
**Subnet Mask:** 255.255.255.0 (/24)  
**Default Gateway:** 192.168.1.254  

---

# 5. Testing and Connectivity Verification  

Verification of the network was performed using the ICMP (Internet Control Message Protocol). A Ping test was conducted from PC0 to PC2 to ensure the signal propagates through the entire bus backbone successfully.  

## Results:  

✔ All 6 PCs successfully communicated on the same segment  

✔ Ping from PC0 to PC2 returned successful replies  

✔ Removing the central cable caused all subsequent devices to lose connectivity, confirming the primary weakness of bus topology  

✔ Scalability Test: Adding a 7th device only requires inserting an additional intermediary device — demonstrating ease of expansion  
<img width="842" height="1030" alt="image" src="https://github.com/user-attachments/assets/5d760d2d-2d0d-4277-a328-ff9c2a083686" />
<img width="830" height="506" alt="image" src="https://github.com/user-attachments/assets/d8e05cdc-4c2b-45bd-bd61-07484a2afcef" />
<img width="731" height="742" alt="image" src="https://github.com/user-attachments/assets/1c66e37e-b518-4442-b10d-ba6f5c59fdcc" />

---

# 6. Advantages vs. Disadvantages  

| Advantages | Disadvantages |
|---|---|
| Simple and easy to set up | A single cable failure disrupts the entire network |
| Cost-effective (less cabling) | Limited cable length and number of devices |
| Easy to extend | Performance degrades as more devices are added |
| Works well for small networks | Difficult to troubleshoot |
| Requires less hardware | Only one device can transmit at a time |

---

# Part A — Fill in the Blanks  

| # | Question | Answer |
|---|---|---|
| 1 | Bus topology utilizes a single central communication line known as a __________. | backbone |
| 2 | In the documented simulation, the network consisted of __________ end devices connected through hubs. | six |
| 3 | The protocol used to verify connectivity between nodes in the report was __________. | ICMP |
| 4 | To prevent signal reflection at the ends of a physical bus cable, __________ are required. | terminators |
| 5 | Removing one central cable in a bus topology causes all subsequent devices to __________. | lose connectivity |
| 6 | The IP address range used in the network configuration was __________. | 192.168.1.0/24 |
| 7 | The process of testing connectivity from one node to another is commonly called a __________. | Ping |
| 8 | All devices in a bus topology share a single __________ communication channel. | shared medium |
| 9 | The software used to simulate the bus topology in this report was __________. | Cisco Packet Tracer |
| 10 | The default gateway assigned to all PCs in this configuration was __________. | 192.168.1.254 |

---

# Part B — Match the Following  

| Column A | Column B | Answer Key |
|---|---|---|
| 1. Bus Backbone | a. Vulnerability point | 1→c |
| 2. PC0 to PC2 Ping | b. Connectivity Test | 2→b |
| 3. Hubs/Switches | c. Shared-medium environment | 3→a |
| 4. 255.255.255.0 | d. Subnet Mask | 4→d |
| 5. Terminator | e. Prevents signal reflection | 5→e |
| 6. ICMP | f. Protocol used for Ping | 6→f |
| 7. 192.168.1.254 | g. Default Gateway | 7→g |
| 8. Cisco Packet Tracer | h. Network simulation software | 8→h |

---

# Part C — True or False  

| # | Statement | Answer |
|---|---|---|
| 1 | Bus topology is highly reliable because a single cable break does not affect other devices. | False |
| 2 | All devices in the design were placed on the same logical segment. | True |
| 3 | Adding a 7th device to this specific bus structure is considered a complex task. | False |
| 4 | The default gateway used for all PCs in the configuration was 192.168.1.254. | True |
| 5 | In bus topology, data travels in only one direction along the backbone. | False |
| 6 | Terminators are used at both ends of the bus cable to prevent signal reflection. | True |
| 7 | ICMP stands for Internet Control Message Protocol. | True |
| 8 | Cisco Packet Tracer is a hardware device used to build networks physically. | False |

---

# Part D — Multiple Choice Questions (MCQs)  

## 1. What happened during the reliability simulation when a central cable was removed?  

- The network speed increased  
- Only the sending device lost connection  
- All subsequent devices lost connectivity ✓  
- The network automatically rerouted data  

## 2. Which software was used to implement and verify this Bus Topology?  

- Microsoft Word  
- Cisco Packet Tracer ✓  
- Adobe Photoshop  
- Python  

## 3. What is the role of a terminator in a bus topology?  

- To increase network speed  
- To assign IP addresses  
- To prevent signal reflection at cable ends ✓  
- To connect two different networks  

## 4. Which protocol was used to test connectivity between PCs?  

- HTTP  
- FTP  
- ICMP ✓  
- SMTP  

## 5. What subnet mask was used for all devices in the network?  

- 255.0.0.0  
- 255.255.0.0  
- 255.255.255.0 ✓  
- 255.255.255.128  

## 6. What is a key disadvantage of Bus Topology?  

- Too many cables are required  
- A single cable failure brings down the entire network ✓  
- Devices cannot share data  
- It requires complex configuration  

## 7. How many PCs were configured in the simulation?  

- 4  
- 5  
- 6 ✓  
- 8  

## 8. Which device was used as the source for the Ping test?  

- PC5  
- PC3  
- PC0 ✓  
- PC2  

---

# Part E — Short Answer Questions  

## Q1. Define Bus Topology based on the report.  

**Answer:**  
Bus Topology is a network design where all devices are connected to a single central communication line called the backbone. All devices share the same medium, and data transmitted by one device is accessible to all others on the network.  

---

## Q2. What was the result of the Ping test from PC0 to PC2?  

**Answer:**  
The Ping test was successful, confirming that data was able to propagate through the entire bus backbone and that all devices were properly communicating on the same logical segment.  

---

## Q3. Name the components used to create the bus backbone in the diagram.  

**Answer:**  
The bus backbone was created using hubs/switches connected in series, along with PCs (PC0-PC5) and a shared communication line serving as the central medium.  

---

## Q4. Why are terminators important in a physical bus topology?  

**Answer:**  
Terminators are placed at both ends of the bus cable to absorb signals that reach the end of the line. Without them, signals would reflect back and cause interference, leading to data corruption and network errors.  

---

## Q5. What does the IP address 192.168.1.0/24 represent?  

**Answer:**  
It represents the network address of the configured LAN. The /24 indicates a subnet mask of 255.255.255.0, allowing up to 254 usable host addresses in the range 192.168.1.1 to 192.168.1.254.  

---

# Conclusion  

The project successfully implemented a functional Bus Topology using Cisco Packet Tracer. The simulation confirmed that:  

- All 6 devices communicated effectively on the shared medium  
- The Ping test (ICMP) validated proper IP configuration and network connectivity  
- The topology's key weakness — full network failure upon cable removal — was demonstrated  
- Scalability was confirmed by easily extending the topology with an additional node  

Bus topology, while simple and cost-effective for small networks, is best suited for environments where reliability and redundancy are not critical priorities. Modern networks have largely replaced it with Star and Mesh topologies for greater fault tolerance.  
