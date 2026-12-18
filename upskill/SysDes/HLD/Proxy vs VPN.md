Tags: #sysdes
Map: [[Proxy Servers]], [[Reverse Proxy vs Load Balancer vs API Gateway]], [[Upskill/SysDes/HLD/Networking Fundamentals|Networking Fundamentals]]

# Proxy vs VPN

> [!summary]
> A **forward proxy** relays requests that an app sends to it. The website usually sees the proxy’s public IP. A **VPN** creates an encrypted path from your device to a VPN server for the traffic your system routes through it.

## One laptop, two apps

Imagine you open a photo in your browser while a terminal command checks the same website. Only the browser has a German proxy configured.

```mermaid
flowchart LR
    B[Browser] --> P[German proxy] --> S[Photo website]
    C[Terminal curl] --> R[Usual internet route] --> S
```

Now turn off the browser proxy and connect a full-tunnel VPN. Both apps use the system route through the VPN. Background updates and DNS lookups can follow it too, depending on the VPN configuration.

```text
Browser ─┐
         ├─ encrypted VPN tunnel ─▶ VPN server ─▶ Website
Terminal ┘
```

## Which IP does the website see?

Your laptop might have a **private IP** like `192.168.1.20` on home Wi-Fi. A public website normally sees the **public exit IP** of your connection. Several devices at home can share the same public IP.

| Setup | Path for the request | Public IP the website sees |
| --- | --- | --- |
| Regular home connection | Laptop → Home router → Website | Home internet connection, e.g. `203.0.113.10` |
| Terminal uses a German proxy | Terminal → German proxy → Website | Proxy exit, e.g. `198.51.100.20` |
| Laptop uses a German VPN | Laptop → VPN tunnel → German VPN server → Website | VPN exit, e.g. `192.0.2.30` |

The IPs above are placeholders. The proxy and the VPN can both show **Germany** in an IP lookup while using different addresses. The lookup answers where **that request** came from. To see whether the browser uses the same route, repeat the check in the browser.

## How the traffic travels

- **Direct connection.** Think of HTTPS as a sealed letter. The network carries it and can see connection details such as the destination IP. HTTPS protects the contents, including passwords and pages, from someone watching the connection.
- **Forward proxy.** Ask a friend in Berlin to send one letter for you. The reply goes back through the friend. A script, browser, or single terminal command can use a proxy while other apps keep their usual routes.
- **VPN.** Put the entire addressed letter in a locked box sent to the VPN server. The operating system routes traffic into a virtual network adapter. The VPN encrypts and wraps those packets for the trip to its server, where the tunnel ends. HTTPS still protects the letter between your app and the website.

A **full-tunnel VPN** normally routes internet traffic from all apps through the VPN. A **split-tunnel VPN** routes only selected traffic. For example, an office VPN can send requests for the company intranet through the tunnel while a personal website uses your usual connection.

## Try the IP check

Disconnect your VPN first. Run the direct check and then repeat it with a proxy you have access to.

```bash
# Direct check. Ignore proxy settings for this command.
curl --noproxy '*' https://api.ipify.org

# Proxy check. Replace the example URL with your proxy's address and port.
curl -x 'http://proxy.example:8080' https://api.ipify.org
```

1. The first command prints the public IP of your regular connection.
2. The second command prints the proxy’s public IP. Open `https://api.ipify.org` in a browser with no proxy configured and it should still show the regular IP. Swap in a US proxy to repeat the video's Germany-to-US example.
3. Connect a full-tunnel VPN and run the **first** command again. It should now show the VPN exit IP. `--noproxy` skips app-level proxies. Your operating system still routes the connection through the VPN.

`-x` is short for `--proxy`. If your proxy requires credentials, add `--proxy-user 'YOUR_USERNAME'` and curl will prompt for the password. If your environment sets `NO_PROXY` for the IP-check site, add `--noproxy ''` to the proxy command.

## What each service can see

- **HTTP proxy with an HTTPS website.** The app asks the proxy to open a connection to the website using `CONNECT`. The proxy sees the requested host and port. With ordinary end-to-end TLS, it relays encrypted traffic and cannot read the page, password, or cookies. Plain HTTP can be readable to the proxy. An HTTPS proxy can separately encrypt the connection from the app to the proxy.
- **VPN.** The Wi-Fi network can see that you are connected to a VPN server. The VPN operator can see where your tunneled traffic goes. Websites can still recognize your login, cookies, or browser fingerprint when your IP changes.

## Which protocols can go through a proxy?

| Tool | What the client asks it to do | Ordinary ping |
| --- | --- | --- |
| Standard HTTP forward proxy | Forward an HTTP request or open a TCP tunnel with `CONNECT` | Uses the system route |
| SOCKS5 proxy | Open a TCP connection or relay UDP if both sides support it | Uses the system route |
| IP VPN | Carry IP packets selected by the routing rules | Can carry ICMP when allowed |

For example, `CONNECT photos.example:443` asks the proxy to open a TCP connection to the photo service. The browser then negotiates TLS through it. The `443` belongs to the website. In `http://proxy.example:8080`, the `8080` belongs to the proxy.

## Why ping skips an HTTP proxy

`ping` sends a small network message called an **ICMP echo request** and checks for a reply. Your operating system sends it using its routing table. An HTTP proxy handles connections that apps explicitly send through it, so setting a browser proxy has no effect on `ping`.

```bash
# Check whether the host answers ICMP over your system's route.
ping -c 3 example.com

# Check whether you can get an HTTPS response through your proxy.
curl -I -x 'http://proxy.example:8080' https://example.com
```

A site can answer the second command while ignoring ping. With a VPN, the ping can travel inside the tunnel if the system routes it there and the network permits ICMP.

The `-c 3` option sends three probes. In curl, `-I` requests headers with HTTP HEAD. A final `200 OK` means the site answered successfully. A `407` means the proxy wants authentication. A proxy’s initial `200 Connection established` only confirms that the tunnel opened. Look for the website’s response after that.

See [[Networking Fundamentals#TCP, UDP and ICMP in one picture|how IP carries these messages]].

## When to use which

| If you need to… | Use |
| --- | --- |
| Check how your site or ads appear in Berlin, Tokyo, and São Paulo from one script | Choose a forward proxy for each request |
| Tunnel your device's internet traffic on café Wi-Fi | Use a full-tunnel VPN |
| Open an internal office service from home | Use the company VPN |
| Route public requests to an internal backend | Put a reverse proxy such as NGINX in front of it |

A **forward proxy** works for the client. A **reverse proxy** works for the service. For example, the browser calls `api.example.com`, NGINX receives the request, and an internal app handles it. A VPN and forward proxy can also be used together. If the proxy connection travels through the VPN, the website normally sees the **proxy** exit IP.

The video uses Webshare for the regional proxy demo. It also shows proxy rotation, which lets successive requests use different exits, and a Claude connector that answers questions about bandwidth usage and proxy locations. The IP check itself just needs curl and access to a proxy.

## References

- [Proxy vs VPN video](https://www.youtube.com/watch?v=CtTRJz-CiX0)
- [Everything curl — HTTP proxies](https://everything.curl.dev/usingcurl/proxies/http.html)
- [SOCKS5 · RFC 1928](https://www.rfc-editor.org/info/rfc1928/)
