# LOGBOOK 13 — FSI — Group 4 — Turn 13  

#### Team
- Guilherme Sá — up202409670  
- Iara Brás — up202208825
- Henrique Vilarinho — up202307037  

---

### 1.1A - Packet Sniffing

In this task, we were asked to use the Scapy Python library to sniff packets transmitted within the `10.9.0.0/24` network from the `seed-attacker` machine.

To create the Scapy program, we first needed to identify which network interface the `seed-attacker` was using to connect to the network. This was done using the ifconfig command and locating the interface assigned the IP address `10.9.0.1`, which corresponds to the `seed-attacker`.

After identifying the correct interface, we implemented a Scapy-based sniffer program configured to capture ICMP packets on that interface.

![Scapy Program](Pictures/log13-1.png)

The program was then executed on the `seed-attacker`, while packets were sent from `hostA` to `hostB`. By observing the output of the sniffer, we verified that the packets transmitted between the two hosts were successfully captured.

![Packages Sniffed](Pictures/log13-2.png)

Finally, we verified that running the sniffer program without root privileges results in an error. This occurs because packet sniffing requires access to raw sockets and the network interface in promiscuous mode, which are restricted operations in Linux and therefore require administrative (root) permissions.

![Permission error](Pictures/log13-3.png)

### 1.1B - Packet Filtering

**ICMP Packets**

Our original sniffer program already included an ICMP filter, meaning that only ICMP packets (for example, ping requests and replies) were captured.

**TCP Packets to Port 23**

To capture TCP packets destined for port 23, we modified the `sniff()` function call in the sniffer program as follows:

```python
pkt = sniff(iface='br-d0be7108b402', filter='tcp and src host 10.9.0.5 and dst port 23', prn=print_pkt)
```

This filter captures only TCP packets originating from `hostA` (`10.9.0.5`) and destined for port 23 (Telnet) on `hostB`.

To verify the correctness of the filter, we attempted to establish a TCP connection from `hostA` to port 23 on hostB using `nc 10.9.0.6 23`

![TCP Packets](Pictures/log13-4.png)

**Packets to or from another subnet**

To capture packets sent to or received from a different subnet, we modified the sniffer program to use the following filter:

```python
pkt = sniff(iface='br-d0be7108b402', filter='net 128.230.0.0/16', prn=print_pkt)
```

This filter captures any packet with a source or destination IP address within the `128.230.0.0/16` network. We verified this by sending a ping from `hostA` to `128.230.0.1`

![Ping to other subnet](Pictures/log13-5.png)

### 1.2 - Spoofing ICMP Packets

In this task, we were asked to spoof an ICMP echo request sent to `hostB` from the `seed-attacker` and cause `hostB` to send the reply to an arbitrary IP address of our choosing.

To achieve this, we created a `spoof.py` program that manually constructs an ICMP echo request packet using Scapy. In this packet, the destination IP address was set to `hostB` (`10.9.0.6`), while the source IP address was spoofed as `1.2.3.4`.

![spoof program](Pictures/log13-6.png)

After transmitting the crafted packet from the `seed-attacker` machine, we used Wireshark to analyze the network traffic. The captured packets confirmed that `hostB` responded to the spoofed source address (`1.2.3.4`) rather than the actual IP address of the `seed-attacker`.

This demonstrates that ICMP does not perform source address validation, allowing an attacker to spoof the source IP address and redirect replies to an arbitrary host.

![wireshark](Pictures/log13-7.png)

### 1.3 - Traceroute

In this task, we implemented a tool to estimate the distance, number of routers, between our container and a selected destination. We developed a Python script that sends ICMP packets with an increasing Time-To-Live (TTL) until it eventually reaches the destination.

**Traceroute Implementation**    

The following code uses the sr1() function to send and wait for the response of a single ICMP packet. We analyze the answer and terminate the program once the source of the response matches the destination IP address, which occurs when the ICMP type is Echo Reply (0).

```python
#!/usr/bin/env python3
from scapy.all import *

inRoute = True
i = 1
target = '8.8.8.8'

while inRoute:
    # Build packet with incremental TTL
    a = IP(dst=target, ttl=i)
    response = sr1(a/ICMP(), timeout=8, verbose=0)

    if response is None:
        print(f"{i} Request timed out.")
    elif response.type == 0:
        # Destination reached
        print(f"{i} {response.src}")
        inRoute = False
    else:
        # Intermediate router identified
        print(f"{i} {response.src}")

    i = i + 1
```

**Results and Observations**    

We observed that the TTL value determines how many hops (routers) a packet can make before being discarded. When the TTL reaches 0, the packet is discarded, and an ICMP "Time Exceeded" message is sent back by the last router that handled it. In our experiments with 8.8.4.4, we reached the destination at hop 13. We noted that this is an estimate, as different packets may follow different routes in a short period.

### 1.4 - Sniffing and-then Spoofing

In this task, we combine sniffing and spoofing to intercept every ICMP echo request and answer with a valid echo reply, even if the destination host is not alive. To make the reply valid, we switch the source (src) and destination (dst) addresses and change the ICMP type to 0 (reply).

**Sniff-and-Spoof Implementation**    
The script monitors the LAN for any ICMP echo requests and immediately sends a spoofed response.


```python
#!/usr/bin/env python3
from scapy.all import *

def send_packet(pkt):
    # Check for ICMP Echo Request (type 8)
    if ICMP in pkt and pkt[ICMP].type == 8:
        src = pkt[IP].src
        dst = pkt[IP].dst
        
        # Build spoofed reply by swapping src/dst
        print(f"Request: src {src} \t dst {dst}")
        print(f"Reply  : src {dst} \t dst {src}\n")
        
        reply = IP(src=dst, dst=src)/ICMP(type=0, id=pkt[ICMP].id, seq=pkt[ICMP].seq)/pkt[Raw].load
        send(reply, verbose=0)

# Sniffing on the bridge interface
pkt = sniff(iface='br-3a313668f771', filter='icmp', prn=send_packet)
```


**Observations and Explanations**    
We performed pings to three specific addresses and recorded the following results:

- Ping 1.2.3.4 (Non-existing Internet host): The program worked as intended and answered the ping. Since 1.2.3.4 is not on the local network, the packet is sent to the gateway, allowing our script to sniff it and generate a spoofed reply.

- Ping 10.9.0.99 (Non-existing LAN host): The ping resulted in "Destination Host Unreachable". Because the IP is on the same network, the host sends ARP "Who has" messages first. Since no one owns the IP, the ARP fails, no ICMP packet is ever sent, and our program has nothing to capture.

- Ping 8.8.8.8 (Existing Internet host): The program worked, but the user received duplicate (DUP!) responses. This occurs because both the real Google server and our spoofing program replied to each ping.



