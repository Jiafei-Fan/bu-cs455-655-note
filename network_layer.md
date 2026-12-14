- network Interface, the boundary between host and physical links, IP address ties to interface
- Network interface controller/cards (NICs)
    * expansion card
    ![alt text](image/nic_expansion_card.png)
    * Onboard Nic
    ![alt text](image/nic_onboard.png)
    * USB dongle
    ![alt text](image/nic_usb.png)

## IPv4
167.199.170.82/27
- network mask 255.255.255.224 -> (11111111 11111111 11111111 11100000)
- address
    * network part, 167.199.70.64 -> (10100111.11000111.01000110.01000000)
    * host part, 167.199.170.95 -> (10100111.11000111.10101010.01011111)

## NAT
Network Address Translation (NAT) is a networking method where a router or firewall modifies IP address information in packet headers while data is in transit, allowing devices on a private network to share public IP addresses and access external networks like the internet.
![alt text](image/nat_eg.png)

## Routing and delivery(forwarding)
- Find out the path
- Find out the next hop
![alt text](image/routing_and_delivery.png)

Routing table: a data table stored in a router **or network host** that lists network destinations and the best paths to reach them
![alt text](image/routing_table_eg.png)
Use TTL(Time to live) field to solve the case routing loop 170.1.0.10

![alt text](image/ethernet_switch.png)

![alt text](image/longest_prefix_match.png)
- 180.70.65.128/25 starts from 180.70.65.128-180.70.65.255
- 180.70.65.192/26 starts from 180.70.65.192-180.70.65.255

180.70.65.209 mathes 180.70.65.192/26 according to **Longest prefix match**

### Route Aggregation
- 140.24.7.0/26 starts from 0 to 63
- 140.24.7.64/26 starts from 63 to 127
- 140.24.7.128/26 starts from 127 to 191
- 140.24.7.192/26 starts from 192 to 255
![alt text](image/route_aggregation.png)

## IP header
![alt text](image/ipv4_header.png)
- Ver: IPv4 or IPv6
- HLEN: header length (unit is 4 bytes)
- Service type
    * DSCP（Differentiated Services Code Point, quality of service QoS level, such as BE0, BE1, ..., AF3 (assured forwarding 3), AF4
    * ECN (Explicit Congestion Notification） **Motivation:** Although a router already detects congestion building up in its queue, it usually has to rely on packet drops to signal traditional TCP.
        + 00 No ECN
        + 01/10 ECN capable
        + 11 Congestion Experienced\
    **How sender knows there is a congestion**:
    This relates to the ECE(ECN-Echo) and CWR(Congestion Window Reduced) field in TCP header
    ![alt text](image/ecn_exchange.png)
    ![alt text](image/ecn_tcp_flags.png)
- Total Length = Header + Payload
- Identification&Flags&Fragmentation offset
- TTL: each time go through a router TTL - 1
- Protocol in transport layer: 17 UDP, 6 TCP

## Fragmentation
different network link supports different MTU(IP header + TCP header + TCP data) maximum transmission unit
![alt text](image/ip_packet_mtu.png)

- 16-bit identification
- 3-bit flags, R-DF-MF, don't fragment, more fragments
- Fragmentation Offset（13 bits, $\text{offset} = \frac {\text{Starting byte position}}{\text{8}}$)
![alt text](image/ipv4_fragmentation_eg.png)

- header overhead
- reassembly failed

- Path MTU discovery


## IPv6
Compared to 32-bit IPv4, IPv6 has 128bit
128/8=16\
2001:0db8:0000:bac5:0000:0000:fed0:8492\
2001 -> 0010 0000 0000 0001\
0db8 -> 0000 1101 1011 1000
...
- 128/16=8 sections

Mixed Representation: fdec:14ab:2311:bbfe:aaaa:bbbb:130.24.24.18

- Dual stack
    * happy eyeball
    ![alt text](image/happy_eyeballs.png)
- Tunneling

# Routing algo
A routing algorithm is the set of rules or math a router uses to pick the best path for data packets to travel from a source to a destination across a network.

## inter-AS routing
## intra-AS routing
Distance vector routing protocols share routing information only with direct neighbors and lack a full network map, whereas link state protocols flood link details across the entire network so every router builds a complete topology map.
1. link state
2. Distance vector

What is link state
(R2, 4)
(R3, 6)
(10.24.7.0/24, 1)
![alt text](image/link_state_topology.png)
![alt text](image/link_state_flooding.png)
Run Dijkstra to get the shortest path to each node
![alt text](image/dijkstra_initial_graph.png)
![alt text](image/dijkstra_shortest_path_tree.png)

![alt text](image/distance_vector_exchange.png)
![alt text](image/poison_reverse.png)
**Poison Reverse**: If Router B's next hop to a certain destination is A, then when B advertises this destination to A, it should set the cost to infinity.




# Link layer
When multiple nodes share the same communication channel, a mechanism is needed to determine which node can transmit data at a given time.

## MAC Protocol
Channel Partitioning and Random Access
- TDMA (Time division multiple Access)
    * TDMA divides time into fixed-length time slots. Each node is assigned a specific time slot in each round and can only transmit during its assigned slot.
    * ![alt text](image/tdma.png)
- FDMA (Frequency Division Multiple Access)
    * FDMA divides the channel's frequency spectrum into multiple frequency bands. Each node is assigned a specific frequency band and can transmit using that band.
    * ![alt text](image/fdma.png)
- Slotted ALOHA
    * When a node obtains a new frame, it transmits the frame at the beginning of the next slot.
    * There are three possible outcomes:
        + Success
        + Collision
        + Idel
    * If a collision occurs, each involved node independently retransmits the frame in subsequent slots with probability \(p\), until the transmission succeeds.
    * the maximum efficiency of Slotted ALOHA approaches 37% under the large-number-of-nodes contention model.
    * ![alt text](image/slotted_aloha.png)
- CSMA/CD (Carrier-Sense Multiple Access with Collision Detection)
    1. Adapter receives datagram from network layer, creates link layer frame
    2. Adapter senses channel: if **idle** (for n bit times): start frame transmission. if **busy**: wait until channel idle, then transmit
    3. If adapter transmits entire frame without collision, NIC is done with frame
    4. If adapter detects another transmission while sending: abort, send jam signal
    5. After sending jam signal, NIC waits a random amount of time and returns to step 2
    * why it sends before detecting if busy, but collision still happen
        - Propagation delay
        ![alt text](image/csma_cd_propagation_delay.png)
    * Random waiting time after $i\text{th}$ colliison: $T_\text{backoff} = K \times 512 \, \text{bit times,} \, \, \text{where} \, K \in\{0,1,2, \dots, 2^i-1\}$ 
    * ![alt text](image/csma_cd_backoff_probability.png)
    * ![alt text](image/csma_cd_backoff_eg.png)
    * ![alt text](image/csma_cd_backoff_solution.png)

# Ethernet
- Connectionless
- unreliable

![alt text](image/ethernet_propagation_delay_eg.png)
$d_{\text{trans}} \ge 2 d_{\text{prop}}$

APR table
(IP, MAC, TTL)

when A broadcast, the router learn its (MAC, port)
![alt text](image/arp_exchange.png)
The host who has the destination mac in broadcast will send APR reply back


![alt text](image/inter_subnet_addressing.png)

