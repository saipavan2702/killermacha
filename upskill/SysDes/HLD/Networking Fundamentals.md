Tags: #sysdes
Map: [[Upskill/SysDes/HLD/Proxy vs VPN|Proxy vs VPN]], [[Upskill/SysDes/HLD/Proxy Servers|Proxy Servers]], [[Upskill/SysDes/HLD/Load Balancing|Load Balancing]], [[Upskill/CS Topics/HTTP Methods|HTTP Methods]]

# Networking Fundamentals

> [!summary]
> A **signal** carries bits across a link. A **MAC address** delivers a frame on the local network. An **IP address** lets routers move a packet between networks. A **transport port** helps the receiving device deliver data to the right service or connection.

## The four layers

The first four OSI layers explain how data moves from your device to another device. Protocols such as HTTP and DNS operate at the application layer above them.

| Layer | What it does | What travels |
| --- | --- | --- |
| 1 · Physical | Sends bits as electrical, light, or radio signals | Bits |
| 2 · Data link | Delivers traffic within the local network using MAC addresses | Frame |
| 3 · Network | Routes traffic across networks using IP addresses | IP packet |
| 4 · Transport | Uses ports to deliver data to the right endpoint | TCP segment or UDP datagram |

The sender adds information as data moves down the stack. The receiver reads and removes it in reverse order. This wrapping is called **encapsulation**.

```text
Application data → TCP segment or UDP datagram → IP packet → link-layer frame → signals
```

## Physical layer

A bit is a 0 or a 1. Eight bits make one byte. The physical layer encodes bits into signals that another device can read.

- **Copper Ethernet** uses electrical signals. Many twisted-pair Ethernet links have a 100 m channel limit.
- **Fiber-optic links** use pulses of light. Fiber supports long-distance, high-capacity links, including undersea cables.
- **Wi-Fi** uses radio signals between wireless devices.

## Data link layer

A **network interface** uses a MAC address for local delivery. Interfaces often start with a factory-assigned address, and devices can also use randomized or configured addresses. A link-layer frame carries a source and destination MAC address.

| Traffic | Who should receive it |
| --- | --- |
| Unicast | One interface |
| Broadcast | Every device in the local broadcast domain. Ethernet uses `FF:FF:FF:FF:FF:FF`. |
| Multicast | Members of a group |

### How a switch forwards frames

1. The switch learns the **source MAC → incoming switch port** mapping.
2. It looks up the **destination MAC**. If the destination is known, the switch forwards the frame to the appropriate port.
3. If the destination is unknown, the switch floods the frame out of the other eligible ports in the same VLAN. This is **unknown unicast flooding**. When the destination sends traffic back, the switch learns its location from that frame's source MAC.

A typical **Wi-Fi access point** bridges the wireless network to wired Ethernet. A home router often combines an access point, a switch, and a router in one box.

### VLANs, trunks, and redundant links

- A **VLAN** creates a separate logical LAN. Guest and staff devices can use the same physical switch while their broadcasts stay within their own VLANs.
- A **trunk** carries multiple VLANs over one link between devices. Ethernet trunks commonly use **802.1Q tags** to identify the VLAN a frame belongs to.
- A **switching loop** can cause broadcast and other flooded frames to circulate and multiply, consuming link capacity. **Spanning Tree Protocol (STP)** keeps the forwarding paths loop-free by blocking redundant paths and can reopen a backup path if an active one fails.
- **Link aggregation** bundles parallel links into one logical link. **LACP** (Link Aggregation Control Protocol) helps devices negotiate that bundle. It increases total capacity across multiple flows and lets traffic continue if a member link fails. A single flow usually stays on one member link.

## Network layer

An **IP address** identifies an interface at the network layer. A device may get a different IP when it joins another network. A **subnet mask**, often written as a prefix length, shows how much of the address identifies the network. In `192.168.1.20/24`, the first 24 bits identify the subnet `192.168.1.0/24`.

### Local delivery and the default gateway

Suppose your laptop is `192.168.1.20/24` and its default gateway is `192.168.1.1`.

| Destination IP | Where the laptop sends the first frame | Which MAC address it needs |
| --- | --- | --- |
| `192.168.1.30` | Directly to the peer on the same subnet | The peer's MAC |
| `203.0.113.80` | To the default gateway | The gateway's MAC |

A switch port is a physical or logical interface. A TCP or UDP port is a number used by software. The two serve different purposes.

**ARP** (Address Resolution Protocol) discovers the MAC address for a local IPv4 address. If the mapping is missing from its cache, the laptop broadcasts an ARP request. The device that owns the IP replies, and the laptop caches the answer. IPv6 uses **Neighbor Discovery** for the equivalent task.

The laptop’s **ARP cache** maps local IPs to MAC addresses. The switch’s **MAC address table** maps MAC addresses to switch ports. The router’s **routing table** maps destination IP prefixes to outgoing interfaces or next hops.

For a remote destination, the first frame is addressed to the gateway's **MAC**, while the IP packet inside carries the remote server's **IP**. At each routed Ethernet hop, the router removes the incoming frame and builds a new one for the next hop. The source and destination IPs normally stay the same unless a device translates them.

### How routers choose a path

A router looks up the destination IP in its **routing table** and uses the most specific matching prefix to choose an outgoing interface or next hop. Routing also lets devices in different VLANs communicate, subject to policy.

| Route | How it gets there or when it applies |
| --- | --- |
| Connected | The router has an interface in that network. |
| Static | An administrator configures the path. The entry itself does not learn alternatives. |
| Dynamic | Routers learn routes using protocols such as OSPF, EIGRP, or BGP and can adapt as paths change. |
| Default | The fallback when no more specific route matches. A home router commonly uses one toward its ISP. |

## How devices join a network and find services

- **DHCP** automatically leases an IP address and typically supplies the subnet mask, default gateway, and DNS resolver. The common initial IPv4 exchange is **DORA**. The client sends **Discover**, the server sends an **Offer**, the client sends a **Request**, and the server sends an **Acknowledgment**.
- **DNS** resolves a name like `youtube.com` to an address the client can connect to. If the answer is absent from the local cache, the client asks a DNS resolver. The resolver can answer from its cache or look up the record through the DNS hierarchy.

### Private IPv4, NAT, and PAT

IPv4 has about 4.3 billion possible addresses. Private ranges such as `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16` can be reused across separate networks. The public internet does not route these private ranges. IPv6 provides a much larger address space.

**NAT** (Network Address Translation) rewrites IP addresses. **PAT** (Port Address Translation) also uses transport ports to let several devices share a public IPv4 address.

| Device | TCP source on the LAN | TCP source the website sees |
| --- | --- | --- |
| Laptop | `192.168.1.20:51512` | `198.51.100.7:62001` |
| Phone | `192.168.1.21:51512` | `198.51.100.7:62002` |

Both devices can use the same source port internally. The router tracks the translations so replies to port `62001` go to the laptop and replies to `62002` go to the phone. The public IP is a documentation example. See [[Upskill/SysDes/HLD/Proxy vs VPN#Which IP does the website see?|which IP a website sees through a proxy or VPN]].

## Transport layer

An IP address gets traffic to the destination. The **transport protocol and port numbers** help the operating system deliver it to the right service or connection. A client usually picks a temporary source port. The destination port commonly follows the service convention, such as TCP `80` for HTTP, TCP `443` for HTTPS, UDP `443` for HTTP/3, or UDP and TCP `53` for traditional DNS.

| Protocol | Delivery behavior | Where it helps |
| --- | --- | --- |
| TCP | Delivers an ordered byte stream and retransmits missing data. | A download where every byte must arrive. |
| UDP | Sends independent datagrams without built-in delivery, ordering, or retransmission guarantees. | A voice call where a late packet may be less useful than keeping the audio moving. |

Applications can add their own reliability over UDP. HTTP/3 uses QUIC to do this.

## ACLs and firewalls

- An **access control list (ACL)** filters traffic with ordered permit and deny rules. A router can use one to block the guest VLAN from reaching the staff subnet. In a typical router ACL, the first matching rule decides the outcome.
- A **stateful firewall** tracks connections and can allow replies to permitted outbound traffic. Firewalls can sit at the network edge or between internal networks. Some also perform NAT, routing, or intrusion prevention.

## Follow one web request

1. Your laptop joins Wi-Fi and gets an IP address, gateway, and DNS resolver through DHCP.
2. You open a website. DNS returns an IP address for its hostname.
3. In this example, the browser opens a TCP connection from a temporary source port to the server's port `443`. The operating system wraps the TCP segments in IP packets addressed to the server.
4. The server is outside the local subnet. The laptop uses ARP if needed to get the gateway's MAC and sends a Wi-Fi frame toward it through the access point.
5. The gateway looks up the server IP and forwards the packet. On a typical home IPv4 connection, it also uses PAT so the reply comes back through the same translation.
6. The server responds on the same TCP connection. The home router reverses its PAT mapping so replies reach the laptop. Once TCP connects, the browser and server establish TLS, then exchange the encrypted HTTP request and response.

## Try it from your terminal

Each command checks a different part of the path.

| Command | What it checks |
| --- | --- |
| `dig example.com A +short` | Which IPv4 addresses DNS returns for the name |
| `ping -c 3 example.com` | Whether the destination replies to ICMP |
| `curl -I https://example.com` | Whether the website returns HTTP headers over HTTPS |

A website can answer HTTPS while ignoring ICMP. For example, a firewall may drop echo requests while allowing TCP port `443`. See [[Upskill/SysDes/HLD/Proxy vs VPN#Why ping skips an HTTP proxy|why ping and curl can take different paths]].

## Where this connects to system design

- [[Upskill/CS Topics/HTTP Methods|HTTP Methods]] covers what the browser or API client asks the server to do once it can reach the service.
- [[Upskill/SysDes/HLD/Proxy Servers|Proxy Servers]] explains how an intermediary can relay requests between clients and servers.
- [[Upskill/SysDes/HLD/Load Balancing|Load Balancing]] explains how a service distributes incoming traffic across backend servers.

## References

- [Networking fundamentals video](https://www.youtube.com/watch?v=ejzVUectnc4)
