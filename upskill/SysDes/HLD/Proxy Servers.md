Tags: #sysdes
Map: [[Upskill/SysDes/HLD/Load Balancing|Load Balancing]], [[Upskill/SysDes/HLD/Blob Storage and CDN|Blob Storage and CDN]], [[Upskill/SysDes/HLD/Networking Fundamentals|Networking Fundamentals]]

# Proxy Servers

> [!summary]
> A **forward proxy** handles outgoing connections for a client. A **reverse proxy** receives incoming connections for a service. Both can apply rules, route requests and cache eligible responses.

## Who chose the proxy?

```mermaid
flowchart LR
    B[Browser] --> F[Office forward proxy]
    F --> R[Photo site's reverse proxy]
    R --> A[Photo app]
    R --> T[Thumbnail service]
```

Your office sets the browser’s proxy. The photo site sets up its own reverse proxy. Both can participate in one request. For HTTPS with ordinary CONNECT, the office proxy sees the destination, while the site’s reverse proxy can read the HTTP path if it terminates TLS.

| Request | Who handles it? | Result |
| --- | --- | --- |
| Browser asks for an approved site | Office forward proxy | Opens the connection |
| Browser asks for a blocked site | Office forward proxy | May deny it with HTTP 403 |
| Browser asks the photo site for `/photos/42` | Site reverse proxy | Routes to the photo app |
| Browser asks for `/thumbnails/42` | Site reverse proxy | Routes to the thumbnail service |

See [[Proxy vs VPN]] for the client’s route and [[Reverse Proxy vs Load Balancer vs API Gateway]] for server-side roles.

## Forward Proxy

### Regional access and filtering

A direct request to YouTube from a restricted network may be blocked. If a permitted US forward proxy can reach the site, the site usually sees the proxy’s public IP. A US VPN can produce a similar IP result by routing packets through a tunnel. Network rules still apply.

### Corporate filtering

The example checks a blocklist. Real filters should parse and match hostnames carefully. A substring can appear inside an unrelated URL.

> [!example]- JavaScript example · expand to read
> ```javascript
> class ForwardProxy {
>     constructor() {
>         this.blockedSites = [
>             'facebook.com',
>             'twitter.com',
>             'netflix.com'
>         ];
>     }
>
>     async handleRequest(url) {
>         // Check if site is blocked
>         if (this.isBlocked(url)) {
>             return {
>                 status: 403,
>                 message: 'Site blocked by company policy'
>             };
>         }
>
>         // Forward request
>         const response = await fetch(url);
>         return response;
>     }
>
>     isBlocked(url) {
>         return this.blockedSites.some(site => url.includes(site));
>     }
> }
>
> // Employee tries to access Facebook
> // Request → Forward Proxy → Blocked!
> ```

### Caching

A cache hit reuses a saved response. A miss fetches a fresh one. Only cache content that can be shared safely. An ordinary CONNECT tunnel keeps HTTPS content encrypted through the forward proxy.

> [!example]- JavaScript example · expand to read
> ```javascript
> class CachingForwardProxy {
>     constructor() {
>         this.cache = new Map();
>     }
>
>     async handleRequest(url) {
>         // Check cache first
>         if (this.cache.has(url)) {
>             console.log('✅ Cache HIT');
>             return this.cache.get(url);
>         }
>
>         console.log('❌ Cache MISS - Fetching from server');
>         const response = await fetch(url);
>
>         // Cache the response
>         this.cache.set(url, response);
>
>         return response;
>     }
> }
> ```

## Reverse Proxy

The public hostname points to the reverse proxy. It can select an internal service by path and then choose a healthy instance of that service.

### Load balancing

Round robin distributes successive requests across backends 1, 2, 3, then starts again at 1.

> [!example]- JavaScript example · expand to read
> ```javascript
> class ReverseProxyLoadBalancer {
>     constructor(servers) {
>         this.servers = servers;
>         this.currentIndex = 0;
>     }
>
>     async handleRequest(req) {
>         // Get next server (round-robin)
>         const server = this.servers[this.currentIndex];
>         this.currentIndex = (this.currentIndex + 1) % this.servers.length;
>
>         console.log(`Routing request to ${server.url}`);
>
>         // Forward to backend server
>         const response = await fetch(`${server.url}${req.path}`, {
>             method: req.method,
>             headers: req.headers,
>             body: req.body
>         });
>
>         return response;
>     }
> }
>
> // Client thinks it's talking to one server
> // But reverse proxy distributes across many
> const proxy = new ReverseProxyLoadBalancer([
>     { url: 'http://backend-1:3000' },
>     { url: 'http://backend-2:3000' },
>     { url: 'http://backend-3:3000' }
> ]);
> ```

### TLS termination

The browser’s encrypted connection ends at the proxy. The example uses HTTP for the next hop. Use verified HTTPS for a backend across an untrusted link.

> [!example]- JavaScript example · expand to read
> ```javascript
> const https = require('https');
> const http = require('http');
> const httpProxy = require('http-proxy');
> const fs = require('fs');
>
> // Reverse proxy handles SSL/TLS
> const proxy = httpProxy.createProxyServer({
>     target: 'http://backend:3000',  // Backend uses plain HTTP
> });
>
> // HTTPS server (handles encryption)
> const httpsServer = https.createServer({
>     key: fs.readFileSync('private-key.pem'),
>     cert: fs.readFileSync('certificate.pem')
> }, (req, res) => {
>     // Decrypt HTTPS request
>     // Forward as HTTP to backend
>     proxy.web(req, res);
> });
>
> httpsServer.listen(443, () => {
>     console.log('Reverse proxy handling SSL on port 443');
> });
>
> // Backend servers don't need to handle SSL!
> // Reverse proxy does all encryption/decryption
> ```

**Benefits:**
- Backend servers simpler (no SSL overhead)
- Single place to manage SSL certificates
- Centralized TLS processing can reduce backend CPU work

### Caching static assets

> [!example]- JavaScript example · expand to read
> ```javascript
> class ReverseProxywithCache {
>     constructor(backendUrl) {
>         this.backend = backendUrl;
>         this.cache = new Map();
>     }
>
>     async handleRequest(req) {
>         // Cache static assets
>         if (this.isStaticAsset(req.path)) {
>             const cacheKey = req.path;
>
>             if (this.cache.has(cacheKey)) {
>                 console.log(`Cache HIT: ${req.path}`);
>                 return this.cache.get(cacheKey);
>             }
>
>             // Fetch from backend
>             const response = await fetch(`${this.backend}${req.path}`);
>
>             // Cache for 1 hour
>             this.cache.set(cacheKey, response);
>             setTimeout(() => this.cache.delete(cacheKey), 3600000);
>
>             return response;
>         }
>
>         // Dynamic requests - always go to backend
>         return await fetch(`${this.backend}${req.path}`);
>     }
>
>     isStaticAsset(path) {
>         const staticExtensions = ['.jpg', '.png', '.css', '.js', '.pdf'];
>         return staticExtensions.some(ext => path.endsWith(ext));
>     }
> }
> ```

### Protecting backend services

> [!example]- JavaScript example · expand to read
> ```javascript
> // Client only knows: api.example.com
> // Reverse proxy maps to internal servers
>
> class SecureReverseProxy {
>     constructor() {
>         this.routes = {
>             '/api/users': 'http://internal-user-service:5000',
>             '/api/products': 'http://internal-product-service:6000',
>             '/api/orders': 'http://internal-order-service:7000'
>         };
>     }
>
>     async handleRequest(req) {
>         // Rate limiting
>         if (!this.checkRateLimit(req.ip)) {
>             return { status: 429, message: 'Too many requests' };
>         }
>
>         // Authentication
>         if (!this.validateToken(req.headers.authorization)) {
>             return { status: 401, message: 'Unauthorized' };
>         }
>
>         // Route to internal service
>         const targetService = this.routes[req.path];
>
>         if (!targetService) {
>             return { status: 404, message: 'Not found' };
>         }
>
>         // Internal services not exposed to internet
>         const response = await fetch(targetService);
>         return response;
>     }
> }
>
> // Attackers can't directly access internal services
> // Must go through reverse proxy security checks
> ```

## Building Your Own Reverse Proxy

### How to read the Node.js example

Follow `GET /api/users` from port `8080` to the user service on port `5001`. The proxy checks its cache and rate limit, chooses a service, adds headers and forwards the request. A missing route returns `404`, a rate limit returns `429`, and an upstream connection failure returns `502`.

> [!note] Teaching examples
> These snippets illustrate individual steps. The larger demo assumes separate backend files and installed dependencies. Its in-memory cache omits expiry and response metadata, and the response listener is registered inside the request handler. In a deployed service, register that listener once, respect cache controls, validate forwarded headers and restrict direct access to backend ports.

> [!example]- JavaScript example · expand to read
> ```javascript
> const http = require('http');
> const httpProxy = require('http-proxy');
>
> // Create proxy server
> const proxy = httpProxy.createProxyServer();
>
> // Backend services
> const services = {
>     '/api/users': 'http://localhost:5001',
>     '/api/products': 'http://localhost:5002',
>     '/api/orders': 'http://localhost:5003'
> };
>
> // Cache for static content
> const cache = new Map();
>
> // Reverse proxy server
> const server = http.createServer(async (req, res) => {
>     console.log(`${req.method} ${req.url}`);
>
>     // 1. Check cache for static assets
>     if (req.url.match(/\.(js|css|png|jpg|jpeg|gif)$/)) {
>         if (cache.has(req.url)) {
>             console.log('✅ Cache HIT');
>             res.writeHead(200, { 'Content-Type': 'application/octet-stream' });
>             res.end(cache.get(req.url));
>             return;
>         }
>     }
>
>     // 2. Rate limiting
>     const clientIP = req.socket.remoteAddress;
>     if (!checkRateLimit(clientIP)) {
>         res.writeHead(429, { 'Content-Type': 'text/plain' });
>         res.end('Too Many Requests');
>         return;
>     }
>
>     // 3. Route to appropriate backend service
>     let targetService = null;
>
>     for (const [path, service] of Object.entries(services)) {
>         if (req.url.startsWith(path)) {
>             targetService = service;
>             break;
>         }
>     }
>
>     if (!targetService) {
>         res.writeHead(404, { 'Content-Type': 'text/plain' });
>         res.end('Route not found');
>         return;
>     }
>
>     // 4. Add custom headers
>     req.headers['X-Forwarded-For'] = clientIP;
>     req.headers['X-Proxy-By'] = 'Custom-Reverse-Proxy';
>
>     // 5. Forward request to backend
>     proxy.web(req, res, { target: targetService }, (error) => {
>         console.error('Proxy error:', error.message);
>         res.writeHead(502, { 'Content-Type': 'text/plain' });
>         res.end('Bad Gateway');
>     });
>
>     // 6. Cache response for static assets
>     proxy.on('proxyRes', (proxyRes, req, res) => {
>         if (req.url.match(/\.(js|css|png|jpg)$/)) {
>             let body = [];
>             proxyRes.on('data', (chunk) => body.push(chunk));
>             proxyRes.on('end', () => {
>                 body = Buffer.concat(body);
>                 cache.set(req.url, body);
>                 console.log(`Cached: ${req.url}`);
>             });
>         }
>     });
> });
>
> // Rate limiting implementation
> const requestCounts = new Map();
>
> function checkRateLimit(ip) {
>     const now = Date.now();
>     const windowMs = 60000; // 1 minute
>     const maxRequests = 100;
>
>     if (!requestCounts.has(ip)) {
>         requestCounts.set(ip, []);
>     }
>
>     const requests = requestCounts.get(ip);
>
>     // Remove old requests outside window
>     const recentRequests = requests.filter(time => now - time < windowMs);
>
>     if (recentRequests.length >= maxRequests) {
>         return false; // Rate limit exceeded
>     }
>
>     recentRequests.push(now);
>     requestCounts.set(ip, recentRequests);
>
>     return true;
> }
>
> // Start reverse proxy
> server.listen(8080, () => {
>     console.log('Reverse proxy running on port 8080');
>     console.log('Routes:');
>     console.log('  /api/users → localhost:5001');
>     console.log('  /api/products → localhost:5002');
>     console.log('  /api/orders → localhost:5003');
> });
> ```

**Testing the reverse proxy:**

```bash
# Terminal 1: Start reverse proxy
node reverse-proxy.js

# Terminal 2: Start backend services
# User service on port 5001
node user-service.js

# Terminal 3: Start product service on port 5002
node product-service.js

# Terminal 4: Make requests
curl http://localhost:8080/api/users
# Routed to localhost:5001

curl http://localhost:8080/api/products
# Routed to localhost:5002
```

**Backend service example:**

> [!example]- JavaScript example · expand to read
> ```javascript
> // user-service.js (runs on port 5001)
> const express = require('express');
> const app = express();
>
> app.get('/api/users', (req, res) => {
>     console.log('User service received request');
>     console.log('Headers:', req.headers['x-forwarded-for']);
>
>     res.json({
>         service: 'user-service',
>         users: [
>             { id: 1, name: 'Alice' },
>             { id: 2, name: 'Bob' }
>         ]
>     });
> });
>
> app.listen(5001, () => {
>     console.log('User service running on port 5001');
> });
> ```

## References

- [[Networking Fundamentals]]
- [[Proxy vs VPN]]
- [HTTP and intermediaries · MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [TLS · OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
