Tags: #sysdes
Map: [[Upskill/SysDes/HLD/Proxy vs VPN|Proxy vs VPN]], [[Upskill/SysDes/HLD/Proxy Servers|Proxy Servers]], [[Upskill/SysDes/HLD/Load Balancing|Load Balancing]], [[Upskill/CS Topics/HTTP Methods|HTTP Methods]]

# Networking Fundamentals

> [!summary]
> A **signal** carries bits across a link. A **MAC address** delivers a frame on the local network. An **IP address** lets routers move a packet between networks. A **transport port** helps the receiving device deliver data to the right service or connection.

## Where does my request go?

Imagine a photo app. Your browser asks for a photo and a server sends it back. **Client** and **server** are jobs. Both programs can run on one laptop. A **host** is a device or system on the network.

```mermaid
flowchart TD
    A["Browser on your laptop"] --> B{"Where is the photo app?"}
    B -->|Here| C["Loopback · 127.0.0.1"]
    B -->|Same subnet| D["Wi-Fi or switch"]
    D --> E["Home server · 192.168.1.30"]
    B -->|Another network| F["Gateway · 192.168.1.1"]
    F --> G["Routers"] --> H["Remote server · 203.0.113.80"]
```

Assume your laptop is `192.168.1.20/24`, with a typical home routing table. The addresses below are examples.

| Where the app runs | What you open | What happens |
| --- | --- | --- |
| Your laptop | `http://127.0.0.1:8080/photos` | The operating system delivers it internally. Wi-Fi can be off. IPv6 loopback is `::1`. |
| Another device at home | `https://photos.home.example/photos` resolving to `192.168.1.30` | Your laptop sends to the peer over the local link. A switch or access point can forward it locally. |
| Another subnet or the internet | `https://photos.example/photos` resolving to `203.0.113.80` | Your laptop sends the first frame toward its gateway. Routers carry the packet onward. |

**Why does localhost work on my laptop but fail on my phone?** On the phone, `localhost` means the phone itself. To reach your laptop, the phone needs the laptop’s reachable LAN address, a server listening on that interface, and permission through the firewall. Guest Wi-Fi can isolate devices even when both show the same Wi-Fi name.

The operating system checks its routes for the destination IP. A company VPN may supply a route to a private subnet. A different server can be next to you on the same subnet, and reaching a different subnet can involve just one office router.

## The seven OSI layers

A **protocol** is a set of rules both sides understand. Read down the table as you send a request and back up as the other device receives it.

| Layer | Question it answers | Example |
| --- | --- | --- |
| 7 · Application | What do I want? | DNS finds an address. HTTP asks for `/photos`. SSH opens a remote shell. |
| 6 · Presentation | How should the data be represented? | UTF-8 encodes text. JPEG encodes a photo. Encryption is often discussed here. |
| 5 · Session | How do we keep a conversation going? | Software manages a conversation and may resume it after reconnecting. |
| 4 · Transport | Which program should receive the data? | TCP delivers an ordered stream. UDP delivers individual datagrams. Both use ports. |
| 3 · Network | Which host and which route? | IPv4 or IPv6 carries packets. ICMP reports network events. |
| 2 · Data link | Who receives this frame on this link? | Ethernet and Wi-Fi use MAC addresses for local delivery. |
| 1 · Physical | How do bits travel? | Radio, light or electrical signals. |

Real internet software usually combines layers 5–7 in the application stack. TLS supplies encryption and session features across that boundary. The model helps describe jobs. A packet rarely has seven separate headers.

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

## TCP, UDP and ICMP in one picture

```text
Web page over HTTP/2     IP → TCP → TLS → HTTP/2
Web page over HTTP/3     IP → UDP → QUIC (includes TLS) → HTTP/3
Typical DNS lookup       IP → UDP → DNS
Ordinary ping            IP → ICMP Echo Request
```

Read each row from the outer packet inward. IP tells the receiver what comes next. TCP and UDP use port numbers. **ICMP** (Internet Control Message Protocol) uses message types and codes. It runs directly over IP and has no TCP or UDP port.

| Situation | What happens |
| --- | --- |
| A piece of a TCP download goes missing | TCP retransmits missing bytes. Later bytes wait until the gap is filled before the app reads them in order. |
| A UDP voice packet goes missing | The app may fill the gap or skip the sound. UDP itself does no retry. QUIC adds reliability for its own streams over UDP. |
| A router cannot deliver a packet | It may return an ICMP Destination Unreachable message. |
| A packet runs out of hops | A router typically sends ICMP Time Exceeded. This helps traceroute discover the path. |
| An IPv6 packet is too large for the next link | ICMPv6 Packet Too Big tells the sender to use smaller packets. Blocking every ICMP message can break working connections. |

### What does ping actually measure?

```text
Laptop  ── ICMP Echo Request ──▶  Host
Laptop  ◀── ICMP Echo Reply ───  Host
           18 ms round trip
```

An example result of `3 sent, 2 received` means one reply was missing during that test. A firewall can ignore ping while the photo app still works. A host can also answer ping while its photo app is stopped. Test the service with an HTTPS request.

## ACLs and firewalls

- An **access control list (ACL)** filters traffic with ordered permit and deny rules. A router can use one to block the guest VLAN from reaching the staff subnet. In a typical router ACL, the first matching rule decides the outcome.
- A **stateful firewall** tracks connections and can allow replies to permitted outbound traffic. Firewalls can sit at the network edge or between internal networks. Some also perform NAT, routing, or intrusion prevention.

## How do I keep the connection secure?

| Scope | What to do | Why |
| --- | --- | --- |
| Just this laptop | Bind the development server to `127.0.0.1` or `::1`. Restrict local access to sensitive data. | Other devices cannot connect through loopback. Other local processes may still connect. |
| Home or office LAN | Use WPA2 or WPA3 on Wi-Fi, restrict incoming ports to intended clients, and use HTTPS with a trusted certificate for the service name. | Wi-Fi protects a wireless link. HTTPS protects data up to the TLS endpoint. |
| Private service from another network | Use an authorized VPN or SSH tunnel, authenticate users and restrict routes and permissions. | The tunnel protects traffic to its endpoint. The app still decides who can read each photo. |
| Public website | Expose HTTPS, validate certificates, keep backend ports private and protect the proxy-to-backend connection with TLS across untrusted links. | Each connection has its own trust boundary. |

**Authentication** checks who signed in. **Authorization** checks whether that account may see photo 42. **Encryption** keeps someone watching the connection from reading the photo. A valid HTTPS connection alone cannot decide who owns it.

## Follow one web request

1. Your laptop joins Wi-Fi and gets an IP address, gateway, and DNS resolver through DHCP.
2. You open a website. DNS returns an IP address for its hostname.
3. In this example, the browser opens a TCP connection from a temporary source port to the server's port `443`. The operating system wraps the TCP segments in IP packets addressed to the server.
4. The server is outside the local subnet. The laptop uses ARP if needed to get the gateway's MAC and sends a Wi-Fi frame toward it through the access point.
5. The gateway looks up the server IP and forwards the packet. On a typical home IPv4 connection, it also uses PAT so the reply comes back through the same translation.
6. The server responds on the same TCP connection. The home router reverses its PAT mapping so replies reach the laptop. Once TCP connects, the browser and server establish TLS, then exchange the encrypted HTTP request and response.

### What happens before the photo arrives?

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS resolver
    participant S as Photo server
    B->>D: Address for photos.example?
    D-->>B: 203.0.113.80
    B->>S: TCP SYN
    S-->>B: SYN + ACK
    B->>S: ACK
    B->>S: TLS ClientHello
    S-->>B: TLS handshake and certificate
    B->>S: Verify identity and finish handshake
    B->>S: Encrypted GET /photos/42
    S-->>B: Encrypted 200 OK and photo
```

This simplified first visit uses a fresh TCP connection. **SYN** starts the connection and **ACK** acknowledges what arrived. TLS checks the server certificate against the requested hostname and a trusted issuer, then both sides use shared traffic keys. With a cached DNS answer or an existing connection, the browser can skip some steps.

## Try it from your terminal

To try loopback on your Mac, start a small server in an empty temporary directory. In a second terminal, run the curl command below. Stop the server with Ctrl+C.

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$(mktemp -d)"
```

```bash
curl --noproxy '*' -I http://127.0.0.1:8080/
```

A `200 OK` response shows that a local program answered on port 8080. Stop the server and repeat the request. If the port is now unused, you should see a connection failure. This exercise needs Python 3 and a free port.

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
- [Networking for developers · Medium](https://medium.com/fissionlabs/networking-fundamentals-for-software-engineers-what-you-cant-ignore-b3213b94fee0)
- [How a packet crosses a router · Practical Networking](https://www.practicalnetworking.net/series/packet-traveling/host-to-host-through-a-router/)
- [ICMP · Cloudflare](https://www.cloudflare.com/en-ca/learning/ddos/glossary/internet-control-message-protocol-icmp/)
- [HTTP · MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [TCP · RFC 9293](https://www.rfc-editor.org/info/rfc9293/)
- [TLS · OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
