# Nginx — Production Study Guide
> A complete reference from zero to enterprise-grade. Built for interviews, real systems, and deep understanding.

---

## Table of Contents

1. [What is Nginx](#1-what-is-nginx)
2. [Installation & File Structure](#2-installation--file-structure)
3. [Your First Server Block](#3-your-first-server-block)
4. [Location Blocks](#4-location-blocks)
5. [Reverse Proxy & Load Balancing](#5-reverse-proxy--load-balancing)
6. [SSL/TLS & HTTPS](#6-ssltls--https)
7. [Caching & Debugging](#7-caching--debugging)
8. [Rate Limiting & Security Hardening](#8-rate-limiting--security-hardening)
9. [Compression & Performance Tuning](#9-compression--performance-tuning)
10. [WebSockets, SSE & Streaming](#10-websockets-sse--streaming)
11. [Nginx as API Gateway](#11-nginx-as-api-gateway)
12. [Microservices Architecture](#12-microservices-architecture)
13. [Logging, Monitoring & Observability](#13-logging-monitoring--observability)
14. [Full Production Config](#14-full-production-config)

---

## 1. What is Nginx

Nginx operates in three primary roles:

```
1. Web Server      → serves static files (HTML, images, CSS, JS) directly
2. Reverse Proxy   → forwards requests to backend apps (Node, Python, etc.)
3. Load Balancer   → distributes traffic across multiple backend servers
```

### The Traffic Cop Mental Model

```
Internet User
      │
      ▼
   [ NGINX ]  ← single entry point
      │
      ├── /images  → serves files directly from disk
      ├── /api     → forwards to your Node.js app
      └── /shop    → forwards to your Python app
```

Nginx receives every request first, then decides what to do. Your app never talks to the internet directly.

### Why Reverse Proxy Your App

| Benefit | Detail |
|---|---|
| Security | Hides app ports, handles SSL |
| Speed | Serves static files at kernel speed |
| Flexibility | One server, many apps |
| Stability | Graceful error pages if app crashes |

### Core Vocabulary

| Term | Meaning |
|---|---|
| **Server block** | Config section that handles a domain/port |
| **Directive** | A single config instruction |
| **Upstream** | Backend app Nginx forwards requests to |
| **Location block** | Rules for a specific URL path |

---

## 2. Installation & File Structure

### Install

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install nginx

# macOS
brew install nginx
```

### Control Commands

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx      # full restart
sudo systemctl reload nginx       # graceful reload — no downtime
sudo systemctl status nginx
sudo nginx -t                     # test config syntax — always run before reload
```

### File Structure (Ubuntu)

```
/etc/nginx/
│
├── nginx.conf                  ← master config file
├── sites-available/            ← your site configs (inactive drafts)
│   └── default
├── sites-enabled/              ← symlinks to active configs
│   └── default → ../sites-available/default
├── conf.d/                     ← alternative config location
└── snippets/                   ← reusable config fragments
```

> `sites-available` = drafts folder. `sites-enabled` = what's live.

### The Master Config: nginx.conf

```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include mime.types;
    include /etc/nginx/sites-enabled/*;
}
```

You rarely edit `nginx.conf` directly. Real work happens in site config files.

### Activation Workflow

```bash
# 1. Create config
sudo nano /etc/nginx/sites-available/mysite.conf

# 2. Activate (symlink)
sudo ln -s /etc/nginx/sites-available/mysite.conf /etc/nginx/sites-enabled/

# 3. Test syntax
sudo nginx -t

# 4. Reload
sudo systemctl reload nginx
```

---

## 3. Your First Server Block

### Example: medex.conf

```bash
sudo nano /etc/nginx/sites-available/medex.conf
```

```nginx
server {
    listen 80;
    server_name medex.local;

    root /var/www/medex;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Create Web Root & Test Page

```bash
sudo mkdir -p /var/www/medex
echo "<h1>Welcome to MedEx</h1>" | sudo tee /var/www/medex/index.html
```

### Activate & Test

```bash
sudo ln -s /etc/nginx/sites-available/medex.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Add Local Domain (for dev)

```bash
sudo nano /etc/hosts
# Add:
127.0.0.1   medex.local
```

Visit `http://medex.local` — done.

### Directive Breakdown

| Directive | Purpose |
|---|---|
| `listen 80` | Accept HTTP on port 80 |
| `server_name medex.local` | Match this domain only |
| `root /var/www/medex` | Files live here |
| `index index.html` | Default file to serve |
| `try_files $uri $uri/ =404` | Find file or return 404 |

---

## 4. Location Blocks

The heart of Nginx config. Rules that say: *"when a request comes in for THIS path, do THAT."*

### The 5 Match Types

```nginx
# 1. PREFIX match (default) — anything starting with /api
location /api { }

# 2. EXACT match — ONLY /about, nothing else
location = /about { }

# 3. CASE-SENSITIVE regex
location ~ \.php$ { }

# 4. CASE-INSENSITIVE regex
location ~* \.(jpg|jpeg|png|gif)$ { }

# 5. PREFIX match — stops regex searching if matched (fastest)
location ^~ /images { }
```

### Match Priority Order (Memorize This)

```
1st  =    exact match
2nd  ^~   prefix, no regex after this
3rd  ~ ~* regex (first match top-to-bottom wins)
4th  /    default prefix
```

### Real-World Multi-Location Config

```nginx
server {
    listen 80;
    server_name medex.local;
    root /var/www/medex;

    # Exact match — fast
    location = /health {
        return 200 "MedEx is alive\n";
        add_header Content-Type text/plain;
    }

    # Cache static assets aggressively
    location ~* \.(jpg|jpeg|png|gif|css|js|ico|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
        access_log off;
    }

    # Reverse proxy to backend
    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # IP-restricted admin
    location /admin {
        allow 192.168.1.0/24;
        deny all;
    }

    # SPA fallback — React/Vue router support
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### try_files Deep Dive

```nginx
try_files $uri =404;                        # file or 404
try_files $uri $uri/ /index.html;           # SPA fallback
try_files $uri $uri/ /index.php?$query_string; # PHP fallback
```

```
$uri      → exact file match
$uri/     → directory index
/index.html → fallback (frontend router handles it)
```

---

## 5. Reverse Proxy & Load Balancing

### Basic Reverse Proxy

```
Browser → Nginx :80 → App :3000 (never exposed to internet)
```

### Upstream Block

```nginx
upstream medex_backend {
    least_conn;
    server 127.0.0.1:3000 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3001 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3002 backup;   # only used if others are down
}

server {
    location /api/ {
        proxy_pass http://medex_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Load Balancing Algorithms

```nginx
# Round Robin (default) — even rotation
upstream medex_backend {
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

# Least Connections — send to server with fewest active connections
upstream medex_backend {
    least_conn;
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

# IP Hash — same user always hits same server (sticky sessions)
upstream medex_backend {
    ip_hash;
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

# Weighted — powerful server gets more traffic
upstream medex_backend {
    server 10.0.0.1:3000 weight=3;
    server 10.0.0.2:3000 weight=1;
}
```

### Algorithm Selection Guide

| Algorithm | Use Case |
|---|---|
| Round Robin | Stateless APIs, equal servers |
| Least Connections | WebSockets, long-lived connections |
| IP Hash | Session-based apps without Redis |
| Weighted | Mixed server capacities |

### Server Flags

```nginx
upstream medex_backend {
    server 10.0.0.1:3000;
    server 10.0.0.2:3000 backup;              # standby only
    server 10.0.0.3:3000 down;                # manually disabled
    server 10.0.0.4:3000 max_fails=3 fail_timeout=30s;
    # 3 failures in 30s → auto marked down
}
```

### DigitalOcean Droplets

```nginx
upstream medex_backend {
    least_conn;
    # Private VPC IPs — not exposed to internet
    server 10.0.0.1:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.2:3000 max_fails=3 fail_timeout=30s;
}
```

Architecture:
```
Internet → [ Nginx Droplet: public IP ] → [ App Droplets: private VPC IPs ]
```

Only Nginx has a public IP. App servers are on private network only.

### WordPress Load Balancing

WordPress is stateful — naive load balancing breaks it.

| Problem | Solution |
|---|---|
| Sessions | Redis shared session store |
| Media uploads | S3 / DigitalOcean Spaces |
| Database | Single shared MySQL |

```nginx
upstream wordpress_pool {
    ip_hash;    # sticky sessions fallback
    server 10.0.0.1:80;
    server 10.0.0.2:80;
}
```

### WordPress + PHP-FPM (Single Server)

```nginx
server {
    listen 80;
    server_name medex.com;
    root /var/www/medex;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(ht|git) {
        deny all;
    }
}
```

> Nginx can't execute PHP. `fastcgi_pass` hands `.php` files to PHP-FPM via FastCGI protocol.

---

## 6. SSL/TLS & HTTPS

### SSL vs TLS

> SSL is deprecated (broken). TLS 1.2+ is what's actually used. Everyone still says "SSL" casually.

### How HTTPS Works

```
1. Browser  → "I want to connect securely"
2. Nginx    → sends SSL certificate (public key + identity proof)
3. Browser  → verifies certificate is signed by trusted CA
4. Both     → negotiate encryption key
5. All traffic is now encrypted
```

### Certificate Types

| Type | Use Case | Cost |
|---|---|---|
| Let's Encrypt | Any production site | Free |
| Self-signed | Local dev only | Free |
| Wildcard `*.medex.com` | All subdomains | Free/Paid |
| EV Certificate | Banks, high trust | Paid |

### Get Certificate with Certbot

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d medex.com -d www.medex.com
sudo certbot renew --dry-run    # test auto-renewal
```

Certbot auto-renews every 90 days via cron. Zero maintenance.

### Generated Files

```
/etc/letsencrypt/live/medex.com/
    ├── cert.pem        ← your certificate
    ├── chain.pem       ← intermediate CA certs
    ├── fullchain.pem   ← cert + chain combined (USE THIS)
    └── privkey.pem     ← private key (NEVER expose)
```

### Production SSL Config

```nginx
# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name medex.com www.medex.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name medex.com www.medex.com;

    ssl_certificate     /etc/letsencrypt/live/medex.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/medex.com/privkey.pem;

    # TLS versions — modern only
    ssl_protocols TLSv1.2 TLSv1.3;

    # Strong ciphers
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # Session cache — skip handshake for returning users
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # OCSP Stapling — faster cert verification
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Referrer-Policy "strict-origin-when-cross-origin";

    location / {
        root /var/www/medex;
        try_files $uri $uri/ /index.html;
    }
}
```

### Key Concepts

| Directive | Purpose |
|---|---|
| `return 301 https://...` | Permanent redirect, SEO-safe |
| `http2` | Enables HTTP/2 — multiplexed, faster |
| `ssl_session_cache` | Caches TLS sessions — skips handshake for returning users |
| `ssl_stapling` | Nginx pre-validates cert — faster for clients |
| `HSTS` | Tells browsers: never use HTTP again for 2 years |

### Self-Signed Cert (Local Dev)

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/medex.key \
  -out /etc/nginx/ssl/medex.crt \
  -subj "/CN=medex.local"
```

---

## 7. Caching & Debugging

### 3 Types of Nginx Cache

| Type | Caches | Use For |
|---|---|---|
| Proxy Cache | Backend responses | APIs, dynamic content |
| FastCGI Cache | PHP-FPM responses | WordPress/PHP |
| Browser Cache | Client-side via headers | Static assets |

### Proxy Cache Setup

```nginx
# In http{} block
http {
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=medex_cache:10m
        max_size=1g
        inactive=60m
        use_temp_path=off;
}
```

```nginx
server {
    proxy_cache medex_cache;
    proxy_cache_valid 200 301 302 10m;
    proxy_cache_valid 404 1m;
    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    proxy_cache_lock on;
    proxy_cache_min_uses 2;

    add_header X-Cache-Status $upstream_cache_status;

    location /api/ {
        proxy_pass http://medex_backend;
        proxy_cache_bypass $cookie_session;
        proxy_no_cache $cookie_session;
        proxy_cache_key "$scheme$request_method$host$request_uri";
    }

    location /api/auth/ {
        proxy_pass http://medex_backend;
        proxy_no_cache 1;
        proxy_cache_bypass 1;
    }
}
```

### Cache Status Values

| Status | Meaning |
|---|---|
| `HIT` | Served from cache |
| `MISS` | Not cached, fetched from backend |
| `BYPASS` | Cache skipped (logged-in user etc) |
| `EXPIRED` | Cache expired, fetching fresh |
| `STALE` | Expired but served anyway (backend down) |
| `UPDATING` | Stale served while fresh copy fetching |

### FastCGI Cache (WordPress/PHP)

```nginx
http {
    fastcgi_cache_path /var/cache/nginx/fastcgi
        levels=1:2
        keys_zone=medex_php:10m
        max_size=512m
        inactive=60m;
}

server {
    set $skip_cache 0;

    if ($request_method = POST)             { set $skip_cache 1; }
    if ($http_cookie ~* "wordpress_logged_in") { set $skip_cache 1; }
    if ($request_uri ~* "/cart|/checkout")  { set $skip_cache 1; }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
        include fastcgi_params;
        fastcgi_cache medex_php;
        fastcgi_cache_valid 200 60m;
        fastcgi_cache_bypass $skip_cache;
        fastcgi_no_cache $skip_cache;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

### Browser Cache Headers

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}

location ~* \.(css|js)$ {
    expires 30d;
    add_header Cache-Control "public, no-transform";
}

location ~* \.(html)$ {
    expires -1;
    add_header Cache-Control "no-store, no-cache";    # never cache HTML
}
```

> Never cache HTML. It references your CSS/JS files — stale HTML = users miss updates.

---

### Debugging with curl

#### Ultimate Timing Command

```bash
curl -o /dev/null -s -w "\
    DNS Lookup:        %{time_namelookup}s\n\
    TCP Connect:       %{time_connect}s\n\
    TLS Handshake:     %{time_appconnect}s\n\
    First Byte (TTFB): %{time_starttransfer}s\n\
    Total Time:        %{time_total}s\n\
    HTTP Status:       %{http_code}\n\
    Download Size:     %{size_download} bytes\n\
" https://medex.com
```

**What to look for:**
- `TLS Handshake = 0.000s` → ssl_session_cache is working ✓
- `TTFB < 200ms` → backend is healthy ✓
- `TTFB > 1s` → backend is slow, investigate

#### Verify HTTP/2

```bash
curl -sI https://medex.com --http2 | grep "HTTP/"
# Expected: HTTP/2 200

curl -vso /dev/null https://medex.com 2>&1 | grep -E "ALPN|HTTP/"
# Expected: * ALPN: server accepted h2
```

#### Check SSL Certificate

```bash
echo | openssl s_client -connect medex.com:443 2>/dev/null \
    | openssl x509 -noout -dates -subject -issuer
```

#### Check TLS Version

```bash
curl -vso /dev/null --tlsv1.2 https://medex.com 2>&1 | grep "SSL connection"
# SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
```

#### Check Cache Headers

```bash
# First request
curl -sI https://medex.com/api/patients | grep -i "x-cache"
# X-Cache-Status: MISS

# Second request
curl -sI https://medex.com/api/patients | grep -i "x-cache"
# X-Cache-Status: HIT ✓
```

#### Full Debugging Cheatsheet

```bash
# Is Nginx running?
sudo systemctl status nginx

# Is config valid?
sudo nginx -t

# Is it listening on right ports?
sudo ss -tlnp | grep nginx

# Is HTTP/2 working?
curl -sI https://medex.com --http2 | grep "HTTP/"

# Is SSL certificate valid?
echo | openssl s_client -connect medex.com:443 2>/dev/null | openssl x509 -noout -dates

# Is cache working?
curl -sI https://medex.com/api/patients | grep x-cache

# TTFB?
curl -o /dev/null -s -w "TTFB: %{time_starttransfer}s\n" https://medex.com

# Any errors?
sudo tail -50 /var/log/nginx/error.log
```

---

## 8. Rate Limiting & Security Hardening

### Rate Limiting — Leaky Bucket Algorithm

Requests come in fast → bucket fills → overflow rejected with 429 → bucket drains at steady rate.

```nginx
http {
    limit_req_zone $binary_remote_addr zone=medex_limit:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=medex_auth:10m  rate=3r/m;
    limit_conn_zone $binary_remote_addr zone=medex_conn:10m;
}

server {
    location /api/ {
        limit_req zone=medex_limit burst=20 nodelay;
        limit_req_status 429;
        limit_conn medex_conn 20;
        proxy_pass http://medex_backend;
    }

    location /api/auth/login {
        limit_req zone=medex_auth burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://medex_backend;
    }
}
```

### Burst vs Nodelay

```
rate=10r/s burst=20              → queues 20, drains at 10r/s, user waits
rate=10r/s burst=20 nodelay      → serves 20 instantly, 429 after that
```

> Use `nodelay` for APIs where delay is worse than rejection.

### Connection Limiting

```nginx
# Rate limiting = requests per second
# Connection limiting = simultaneous open connections

limit_conn medex_conn 20;       # max 20 connections per IP
limit_conn medex_total 1000;    # max 1000 total connections
```

### DDoS Protection

#### Slow Loris Protection

```nginx
client_body_timeout   10s;
client_header_timeout 10s;
keepalive_timeout     65s;
send_timeout          10s;
client_max_body_size  10m;
```

#### Block by IP

```nginx
geo $blocked_ip {
    default         0;
    192.168.1.100   1;
    10.0.0.0/8      1;
}

server {
    if ($blocked_ip) { return 444; }    # 444 = close connection silently
}
```

#### Block by User Agent

```nginx
map $http_user_agent $blocked_agent {
    default     0;
    ~*scrapy    1;
    ~*nikto     1;
    ""          1;    # empty UA
}

server {
    if ($blocked_agent) { return 444; }
}
```

> `return 444` closes the connection with no response — wastes zero bandwidth on attackers.

#### Block Attack Patterns

```nginx
if ($query_string ~* "union.*select|drop.*table") { return 444; }
if ($query_string ~* "<script|javascript:")        { return 444; }
if ($request_uri ~* "\.\./")                       { return 444; }
if ($request_method !~ ^(GET|POST|PUT|DELETE|PATCH|OPTIONS)$) { return 444; }
```

### Security Hardening

```nginx
http {
    server_tokens off;    # hide Nginx version from headers and error pages
}
```

```nginx
server {
    # Block hidden files
    location ~ /\. {
        deny all;
        return 404;
    }

    # Block sensitive files
    location ~* \.(env|log|conf|bak|sql|sh)$ {
        deny all;
        return 404;
    }
}
```

---

## 9. Compression & Performance Tuning

### Gzip

```nginx
http {
    gzip on;
    gzip_min_length 1024;
    gzip_comp_level 6;          # 1 (fastest) to 9 (smallest). 6 = sweet spot
    gzip_vary on;
    gzip_proxied any;
    gzip_types
        text/plain text/css text/javascript
        application/json application/javascript
        image/svg+xml font/woff font/woff2;
}
```

> Never compress already-compressed formats: jpg, png, gif, mp4, zip.

### Brotli (20-30% better than gzip)

```bash
sudo apt install nginx-module-brotli
```

```nginx
# Top of nginx.conf
load_module modules/ngx_http_brotli_filter_module.so;
load_module modules/ngx_http_brotli_static_module.so;

http {
    brotli on;
    brotli_comp_level 6;
    brotli_min_length 1024;
    brotli_types text/plain text/css application/json application/javascript image/svg+xml;
}
```

Nginx serves Brotli to supporting browsers, falls back to gzip automatically.

### Static Pre-compression

```bash
gzip -k -9 /var/www/medex/assets/*.js
gzip -k -9 /var/www/medex/assets/*.css
```

```nginx
location ~* \.(js|css|svg|json)$ {
    gzip_static on;     # serves .gz file directly (no CPU cost at request time)
    brotli_static on;   # serves .br file directly
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

### Worker Tuning

```nginx
worker_processes auto;          # match CPU core count
worker_rlimit_nofile 65535;     # max open files per worker

events {
    worker_connections 4096;    # max connections per worker
    multi_accept on;            # accept multiple connections at once
    use epoll;                  # most efficient on Linux
}
```

> Total max connections = `worker_processes × worker_connections`

### TCP Performance (Always Use Together)

```nginx
http {
    sendfile        on;     # kernel sends files directly — fastest for static
    tcp_nopush      on;     # send headers + file start in one packet
    tcp_nodelay     on;     # send data immediately, no buffering
    keepalive_timeout  65s;
    keepalive_requests 1000;
}
```

### Open File Cache

```nginx
http {
    open_file_cache max=10000 inactive=30s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
}
```

Caches open file descriptors — eliminates millions of filesystem calls per hour under heavy traffic.

### Upstream Keepalive

```nginx
upstream medex_backend {
    server 10.0.0.1:3000;
    keepalive 32;               # keep 32 connections open — reuse TCP connections
}

server {
    location /api/ {
        proxy_pass http://medex_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";   # required for keepalive to work
    }
}
```

### Debug Compression

```bash
# Verify gzip
curl -sI -H "Accept-Encoding: gzip" https://medex.com/api/data | grep "content-encoding"
# content-encoding: gzip

# Verify brotli
curl -sI -H "Accept-Encoding: br" https://medex.com/assets/app.js | grep "content-encoding"
# content-encoding: br
```

---

## 10. WebSockets, SSE & Streaming

### Comparison Table

| | WebSocket | SSE | Long Polling |
|---|---|---|---|
| Direction | Bidirectional | Server → Client | Server → Client |
| Protocol | WS/WSS | HTTP | HTTP |
| Reconnect | Manual | Automatic | Manual |
| Complexity | High | Low | Medium |
| Use Case | Chat, games | Notifications, AI streaming | Legacy |

### WebSocket Config

```nginx
http {
    map $http_upgrade $connection_upgrade {
        default     upgrade;
        ''          close;
    }

    upstream medex_ws_backend {
        ip_hash;    # sticky — WebSocket state is server-bound
        server 10.0.0.1:3000;
        server 10.0.0.2:3000;
    }
}

server {
    location /ws/ {
        proxy_pass http://medex_ws_backend;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;       # critical
        proxy_set_header Connection $connection_upgrade;  # critical

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_read_timeout 3600s;   # 1 hour — WebSockets stay open
        proxy_send_timeout 3600s;
        proxy_buffering off;        # send data immediately
        proxy_cache off;
    }
}
```

> Without `Upgrade` and `Connection` headers, WebSocket connections are rejected.

### SSE Config

```nginx
location /api/stream/ {
    proxy_pass http://medex_backend;
    proxy_http_version 1.1;

    proxy_set_header Connection '';
    proxy_buffering off;                # critical — flush chunks immediately
    proxy_cache off;
    proxy_read_timeout 86400s;

    add_header Content-Type text/event-stream;
    add_header Cache-Control no-cache;
    add_header X-Accel-Buffering no;   # disable Nginx buffering for SSE
}
```

> `X-Accel-Buffering: no` is the key directive — tells Nginx to stop buffering and flush each chunk instantly.

### Video Streaming

```nginx
location /media/ {
    root /var/www/medex;
    add_header Accept-Ranges bytes;     # enables video seeking
    sendfile on;
    tcp_nopush on;

    limit_rate_after 10m;               # after 10MB...
    limit_rate 2m;                      # throttle to 2MB/s per connection

    expires 7d;
}
```

### MP4 Pseudo-Streaming (Seek Without Full Download)

```nginx
location /media/videos/ {
    mp4;
    mp4_buffer_size 1m;
    mp4_max_buffer_size 5m;
    # /video.mp4?start=60 → seeks to 60s without full download
}
```

### Debug Real-Time

```bash
# Check WebSocket handshake
curl -sI -H "Upgrade: websocket" \
         -H "Connection: Upgrade" \
         -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
         -H "Sec-WebSocket-Version: 13" \
         https://medex.com/ws/
# Expected: HTTP/1.1 101 Switching Protocols

# Check SSE streaming
curl -N https://medex.com/api/stream/notifications
# -N disables buffering — see chunks arrive in real time
```

---

## 11. Nginx as API Gateway

### What an API Gateway Does

```
✓ Single entry point for all services
✓ Authentication / token validation (auth_request)
✓ Rate limiting per route
✓ CORS handling centrally
✓ SSL termination (services don't need certs)
✓ Request routing to correct service
✓ Request/response transformation
✓ Centralized logging with request ID tracing
✓ Load balancing per service
```

### Upstream Pool Per Service

```nginx
upstream medex_auth     { least_conn; server 10.0.0.10:3001; keepalive 32; }
upstream medex_patients { least_conn; server 10.0.0.20:3002; keepalive 32; }
upstream medex_billing  { least_conn; server 10.0.0.30:3003; keepalive 16; }
upstream medex_reports  { server 10.0.0.40:3004; keepalive 8; }
```

### Rate Zones Per Service

```nginx
limit_req_zone $binary_remote_addr zone=auth_limit:10m    rate=5r/m;
limit_req_zone $binary_remote_addr zone=patient_limit:10m rate=30r/s;
limit_req_zone $binary_remote_addr zone=reports_limit:10m rate=5r/s;
```

### auth_request — Token Validation at Gateway

```nginx
# Internal auth subrequest
location = /internal/auth {
    internal;
    proxy_pass http://medex_auth/validate;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header Authorization $http_authorization;
    proxy_cache medex_cache;
    proxy_cache_valid 200 30s;
    proxy_cache_key "auth:$http_authorization";
}
```

```nginx
# Protected route
location /api/v1/patients/ {
    auth_request /internal/auth;    # validate token first

    # Pass user info from auth response to backend
    auth_request_set $auth_user_id   $upstream_http_x_user_id;
    auth_request_set $auth_user_role $upstream_http_x_user_role;
    proxy_set_header X-User-ID   $auth_user_id;
    proxy_set_header X-User-Role $auth_user_role;

    limit_req zone=patient_limit burst=50 nodelay;
    proxy_pass http://medex_patients;
}
```

### Request ID Tracing

```nginx
proxy_set_header X-Request-ID $request_id;
add_header X-Request-ID $request_id always;
```

Every service logs the same `X-Request-ID`. One ID traces a request across every service.

```bash
grep "abc123" /var/log/nginx/access.log
grep "abc123" /var/log/patient-service/app.log
grep "abc123" /var/log/billing-service/app.log
```

### API Versioning

```nginx
location /api/v1/ { proxy_pass http://medex_patients_v1; }
location /api/v2/ { proxy_pass http://medex_patients_v2; }
```

### Canary Deployments

```nginx
split_clients "$request_id" $patients_upstream {
    5%      medex_patients_v2;    # 5% gets new version
    *       medex_patients_v1;    # 95% stays stable
}

location /api/v1/patients/ {
    proxy_pass http://$patients_upstream;
}
```

### Response Transformation

```nginx
location /api/v1/patients/ {
    proxy_pass http://medex_patients;
    proxy_hide_header X-Powered-By;
    proxy_hide_header X-Internal-Server;
    add_header X-Response-Time $upstream_response_time always;
}
```

### Health Check Endpoint

```nginx
location = /api/v1/health {
    access_log off;
    return 200 '{"status":"ok","service":"medex-gateway"}';
    add_header Content-Type application/json;
}
```

### Nginx vs Other API Gateways

| Feature | Nginx | Kong | AWS API GW |
|---|---|---|---|
| Cost | Free | Free/Paid | Pay per request |
| Auth | auth_request | Plugin | Built-in |
| Config | File-based | API/UI | Console/Terraform |
| Control | Full | High | Limited |
| Interview value | Very High | Medium | Low |

---

## 12. Microservices Architecture

### 3 Nginx Patterns in Microservices

```
Pattern 1 — Edge Proxy    → one Nginx facing internet
Pattern 2 — Sidecar Proxy → one Nginx per service
Pattern 3 — Service Mesh  → Nginx between every service pair
```

### Pattern 1: Edge Proxy

```
Internet → [ Nginx Edge ] → auth-service
                          → patient-service
                          → billing-service
```

External traffic only. Services communicate directly internally.

### Pattern 2: Sidecar Proxy

```
┌─────────────────────────┐
│   Patient Service Pod   │
│  [ Nginx Sidecar :80 ]  │
│  [ Node.js App  :3000 ] │
└─────────────────────────┘
```

Each service team owns their Nginx config. App never exposes itself directly.

### Pattern 3: Service Mesh

```
patient-service → [ Nginx ] ──mTLS──→ [ Nginx ] → billing-service
```

Every service-to-service call encrypted and observable. What Istio/Linkerd automate.

### mTLS Between Services

```nginx
server {
    listen 443 ssl;
    ssl_certificate     /etc/ssl/billing/server.crt;
    ssl_certificate_key /etc/ssl/billing/server.key;
    ssl_client_certificate /etc/ssl/ca/medex-ca.crt;
    ssl_verify_client on;    # reject without valid client cert

    if ($ssl_client_s_dn !~ "CN=(patient-service|medex-gateway)") {
        return 403 '{"error":"unauthorized service"}';
    }

    location / {
        proxy_pass http://127.0.0.1:3003;
    }
}
```

### Blue-Green Deployments

```nginx
upstream medex_patients {
    server 10.0.0.20:3002;      # Blue — current live
    # server 10.0.0.21:3002;   # Green — new version
}
```

Switch traffic with one line change + `sudo nginx -s reload`. Zero downtime.

### Circuit Breaker Pattern

```nginx
upstream medex_billing {
    server 10.0.0.30:3003 max_fails=3 fail_timeout=30s;
    server 10.0.0.31:3003 max_fails=3 fail_timeout=30s;
    server 10.0.0.32:3003 backup;   # circuit trips to this
}

server {
    location /api/v1/billing/ {
        proxy_pass http://medex_billing;
        proxy_cache_use_stale error timeout http_502 http_503 http_504;

        error_page 502 503 504 = @billing_fallback;
    }

    location @billing_fallback {
        return 503 '{"error":"billing_unavailable","retry_after":30}';
        add_header Content-Type application/json;
        add_header Retry-After 30;
    }
}
```

> After `max_fails` failures in `fail_timeout`, server is marked down automatically. Prevents cascade failures.

### Dynamic Service Discovery (Kubernetes)

```nginx
http {
    resolver 10.96.0.10 valid=10s;    # kube-dns

    server {
        location /api/v1/patients/ {
            # Variable forces re-resolution at DNS TTL
            # Without variable, Nginx caches DNS at startup forever
            set $patient_upstream "patient-service.medex.svc.cluster.local";
            proxy_pass http://$patient_upstream:3002;
        }
    }
}
```

> Using a variable for `proxy_pass` is critical in Kubernetes — without it, Nginx caches the DNS resolution at startup and never updates when pod IPs change.

### Fault Isolation

```nginx
upstream medex_patients { server 10.0.0.20:3002; keepalive 64; }
upstream medex_billing  { server 10.0.0.30:3003; keepalive 16; }
upstream medex_reports  { server 10.0.0.40:3004; keepalive 8;  }
```

Reports going down only consumes its 8 keepalive connections. Patients and billing unaffected.

### Nginx Ingress Controller (Kubernetes)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: medex-ingress
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  rules:
  - host: api.medex.com
    http:
      paths:
      - path: /api/v1/patients
        backend:
          service:
            name: patient-service
            port: 3002
```

This YAML generates the exact Nginx config we've been writing. Knowing raw Nginx = understanding what Kubernetes Ingress does under the hood.

---

## 13. Logging, Monitoring & Observability

### The 3 Pillars

```
Logs     → what happened
Metrics  → how much / how fast / how many
Traces   → where time was spent across services
```

### Production JSON Log Format

```nginx
http {
    log_format json_combined escape=json
    '{'
        '"timestamp":"$time_iso8601",'
        '"request_id":"$request_id",'
        '"method":"$request_method",'
        '"uri":"$request_uri",'
        '"status":$status,'
        '"request_time":$request_time,'
        '"upstream_time":"$upstream_response_time",'
        '"upstream_addr":"$upstream_addr",'
        '"upstream_status":"$upstream_status",'
        '"bytes_sent":$bytes_sent,'
        '"client_ip":"$remote_addr",'
        '"real_ip":"$http_x_forwarded_for",'
        '"user_agent":"$http_user_agent",'
        '"cache_status":"$upstream_cache_status",'
        '"ssl_protocol":"$ssl_protocol"'
    '}';

    access_log /var/log/nginx/access.log json_combined;
    error_log  /var/log/nginx/error.log warn;
}
```

### Separate Logs Per Service

```nginx
location /api/v1/patients/ {
    access_log /var/log/nginx/patients.log json_combined;
    proxy_pass http://medex_patients;
}

location = /api/v1/health {
    access_log off;     # don't log health checks — noise
    return 200;
}

location ~* \.(jpg|png|css|js)$ {
    access_log off;     # don't log assets — noise
    expires 1y;
}
```

### Conditional Logging

```nginx
map $status $log_errors_only {
    ~^[23]  0;      # skip 2xx and 3xx
    default 1;      # log 4xx and 5xx only
}

map $request_time $slow_request {
    ~^0\.[0-4]  0;  # under 500ms — skip
    default     1;  # over 500ms — log
}

server {
    access_log /var/log/nginx/access.log json_combined;
    access_log /var/log/nginx/errors.log json_combined if=$log_errors_only;
    access_log /var/log/nginx/slow.log   json_combined if=$slow_request;
}
```

### Log Rotation

```bash
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    sharedscripts
    postrotate
        nginx -s reopen
    endscript
}
```

### Nginx Status Page (Basic Metrics)

```nginx
location = /nginx_status {
    stub_status on;
    allow 127.0.0.1;
    allow 10.0.0.0/8;
    deny all;
}
```

```
Active connections: 291
Reading: 6  Writing: 179  Waiting: 106
```

### Useful Log Analysis Commands

```bash
# Top 10 slowest endpoints
cat /var/log/nginx/access.log | python3 -c "
import sys, json
from collections import defaultdict
times = defaultdict(list)
for line in sys.stdin:
    l = json.loads(line)
    times[l['uri']].append(float(l['request_time']))
ranked = sorted(times.items(), key=lambda x: sum(x[1])/len(x[1]), reverse=True)
for uri, t in ranked[:10]:
    print(f'{sum(t)/len(t)*1000:.0f}ms avg  {uri}')
"

# Error rate
cat /var/log/nginx/access.log | python3 -c "
import sys, json
lines = [json.loads(l) for l in sys.stdin]
total = len(lines)
errors = sum(1 for l in lines if l['status'] >= 500)
print(f'Error rate: {errors/total*100:.2f}%  ({errors}/{total})')
"

# Cache hit ratio
cat /var/log/nginx/access.log | python3 -c "
import sys, json
from collections import Counter
cache = Counter(json.loads(l).get('cache_status','') for l in sys.stdin)
total = sum(cache.values())
hits = cache.get('HIT', 0)
print(f'Cache hit ratio: {hits/total*100:.1f}%')
print(dict(cache))
"

# Status code distribution
cat /var/log/nginx/access.log | python3 -c "
import sys, json
from collections import Counter
codes = Counter(json.loads(l)['status'] for l in sys.stdin)
for code, count in sorted(codes.items()):
    print(f'HTTP {code}: {count}')
"

# Watch slow requests live
tail -f /var/log/nginx/access.log | python3 -c "
import sys, json
for line in sys.stdin:
    l = json.loads(line)
    t = float(l.get('upstream_time', 0) or 0)
    if t > 1.0:
        print(f'SLOW: {t*1000:.0f}ms  {l[\"method\"]} {l[\"uri\"]}')
"
```

### ELK Stack Integration

```
Nginx JSON logs → Filebeat → Elasticsearch → Kibana
```

```yaml
# /etc/filebeat/filebeat.yml
filebeat.inputs:
  - type: log
    paths:
      - /var/log/nginx/access.log
    json.keys_under_root: true
    fields:
      service: nginx
      environment: production

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "medex-nginx-%{+yyyy.MM.dd}"
```

### Prometheus Alerting Rules

```yaml
groups:
  - name: nginx
    rules:
    - alert: NginxHighErrorRate
      expr: rate(nginx_http_requests_total{status=~"5.."}[5m]) > 0.05
      for: 2m
      annotations:
        summary: "Error rate above 5%"

    - alert: NginxDown
      expr: nginx_up == 0
      for: 30s
      annotations:
        summary: "Nginx is down"

    - alert: NginxHighConnections
      expr: nginx_connections_active > 3000
      for: 5m
      annotations:
        summary: "Active connections above 3000"
```

---

## 14. Full Production Config

The complete `medex.conf` — everything combined.

### nginx.conf

```nginx
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    multi_accept on;
    use epoll;
}

http {
    # Basics
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65s;
    keepalive_requests 1000;
    server_tokens off;

    # MIME types
    include mime.types;
    default_type application/octet-stream;

    # File cache
    open_file_cache max=10000 inactive=30s;
    open_file_cache_valid 60s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;

    # Gzip
    gzip on;
    gzip_comp_level 6;
    gzip_min_length 1024;
    gzip_vary on;
    gzip_proxied any;
    gzip_types text/plain text/css application/json application/javascript image/svg+xml font/woff2;

    # Brotli
    brotli on;
    brotli_comp_level 6;
    brotli_min_length 1024;
    brotli_types text/plain text/css application/json application/javascript image/svg+xml font/woff2;

    # Rate limiting zones
    limit_req_zone $binary_remote_addr zone=medex_general:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=medex_auth:10m    rate=3r/m;
    limit_conn_zone $binary_remote_addr zone=medex_conn:10m;

    # Proxy cache
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=medex_cache:10m
        max_size=1g
        inactive=60m
        use_temp_path=off;

    # Upstream services
    upstream medex_backend {
        least_conn;
        server 10.0.0.1:3000 max_fails=3 fail_timeout=30s;
        server 10.0.0.2:3000 max_fails=3 fail_timeout=30s;
        server 10.0.0.3:3000 backup;
        keepalive 32;
    }

    # WebSocket upgrade map
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    # Block bad agents
    map $http_user_agent $blocked_agent {
        default  0;
        ~*scrapy 1;
        ~*nikto  1;
        ""       1;
    }

    # JSON logging
    log_format json_combined escape=json
    '{'
        '"timestamp":"$time_iso8601",'
        '"request_id":"$request_id",'
        '"method":"$request_method",'
        '"uri":"$request_uri",'
        '"status":$status,'
        '"request_time":$request_time,'
        '"upstream_time":"$upstream_response_time",'
        '"upstream_addr":"$upstream_addr",'
        '"bytes_sent":$bytes_sent,'
        '"client_ip":"$remote_addr",'
        '"cache_status":"$upstream_cache_status"'
    '}';

    include /etc/nginx/sites-enabled/*;
}
```

### medex.conf

```nginx
# HTTP → HTTPS redirect
server {
    listen 80;
    server_name medex.com www.medex.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name medex.com www.medex.com;

    # SSL
    ssl_certificate     /etc/letsencrypt/live/medex.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/medex.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;

    # Security headers
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header X-Request-ID $request_id always;

    # Timeouts
    client_body_timeout 10s;
    client_header_timeout 10s;
    client_max_body_size 10m;

    # Proxy defaults
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Request-ID $request_id;
    proxy_connect_timeout 10s;
    proxy_send_timeout 30s;
    proxy_read_timeout 30s;

    # Block bad actors
    if ($blocked_agent)             { return 444; }
    if ($request_uri ~* "\.\./")    { return 444; }
    if ($query_string ~* "union.*select|drop.*table") { return 444; }
    if ($request_method !~ ^(GET|POST|PUT|DELETE|PATCH|OPTIONS)$) { return 444; }

    # Logging
    access_log /var/log/nginx/medex.log json_combined;
    error_log  /var/log/nginx/medex-error.log warn;

    # Health check
    location = /health {
        access_log off;
        return 200 '{"status":"ok"}';
        add_header Content-Type application/json;
    }

    # Auth — strict rate limit
    location /api/auth/ {
        limit_req zone=medex_auth burst=5 nodelay;
        limit_req_status 429;
        proxy_pass http://medex_backend;
    }

    # Auth validation (internal only)
    location = /internal/auth {
        internal;
        proxy_pass http://medex_backend/validate;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header Authorization $http_authorization;
        proxy_cache medex_cache;
        proxy_cache_valid 200 30s;
        proxy_cache_key "auth:$http_authorization";
    }

    # API — protected + cached
    location /api/ {
        auth_request /internal/auth;
        auth_request_set $auth_user_id $upstream_http_x_user_id;
        proxy_set_header X-User-ID $auth_user_id;

        limit_req zone=medex_general burst=20 nodelay;
        limit_conn medex_conn 20;
        limit_req_status 429;

        proxy_pass http://medex_backend;
        proxy_cache medex_cache;
        proxy_cache_valid 200 5m;
        proxy_cache_bypass $cookie_session;
        proxy_no_cache $cookie_session;
        add_header X-Cache-Status $upstream_cache_status always;

        error_page 502 503 504 = @api_fallback;
    }

    location @api_fallback {
        return 503 '{"error":"service_unavailable"}';
        add_header Content-Type application/json;
    }

    # WebSocket
    location /ws/ {
        proxy_pass http://medex_backend;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_buffering off;
        proxy_cache off;
    }

    # SSE / streaming
    location /api/stream/ {
        proxy_pass http://medex_backend;
        proxy_set_header Connection '';
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 86400s;
        add_header X-Accel-Buffering no;
    }

    # Static assets
    location ~* \.(jpg|jpeg|png|gif|ico|woff2|svg)$ {
        root /var/www/medex;
        gzip_static on;
        brotli_static on;
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    location ~* \.(css|js)$ {
        root /var/www/medex;
        gzip_static on;
        brotli_static on;
        expires 30d;
        add_header Cache-Control "public, no-transform";
        access_log off;
    }

    # Block hidden/sensitive files
    location ~ /\. {
        deny all;
        return 404;
    }

    location ~* \.(env|log|conf|bak|sql|sh)$ {
        deny all;
        return 404;
    }

    # Nginx metrics (internal only)
    location = /nginx_status {
        stub_status on;
        allow 127.0.0.1;
        allow 10.0.0.0/8;
        deny all;
        access_log off;
    }

    # SPA fallback — must be last
    location / {
        root /var/www/medex;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## Quick Reference

### Key Variables

| Variable | Value |
|---|---|
| `$uri` | Current request URI |
| `$request_uri` | URI with query string |
| `$host` | Request host header |
| `$remote_addr` | Client IP |
| `$http_x_forwarded_for` | Real IP behind proxy |
| `$scheme` | http or https |
| `$request_method` | GET, POST, etc |
| `$upstream_response_time` | Backend response time |
| `$upstream_cache_status` | HIT, MISS, BYPASS, etc |
| `$request_id` | Unique request identifier |
| `$ssl_protocol` | TLSv1.2, TLSv1.3 |
| `$http_upgrade` | WebSocket upgrade header |

### Status Codes to Know

| Code | Meaning in Nginx Context |
|---|---|
| 200 | OK |
| 301 | Permanent redirect (HTTP → HTTPS) |
| 302 | Temporary redirect |
| 400 | Bad request |
| 401 | Unauthorized (auth_request failed) |
| 403 | Forbidden (IP blocked, mTLS failed) |
| 404 | Not found (try_files fallback) |
| 429 | Too many requests (rate limited) |
| 444 | Nginx: close connection silently |
| 499 | Client closed connection |
| 502 | Bad gateway (upstream down) |
| 503 | Service unavailable |
| 504 | Gateway timeout |

### Essential Commands

```bash
sudo nginx -t                    # test config
sudo nginx -s reload             # graceful reload
sudo nginx -s stop               # fast shutdown
sudo nginx -s quit               # graceful shutdown
sudo nginx -V                    # show compiled modules
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
sudo ss -tlnp | grep nginx       # check listening ports
```

---

## Interview Cheatsheet

### Most Asked Questions

**Q: How does Nginx handle concurrent connections?**
> Nginx uses an event-driven, non-blocking architecture with epoll. One worker can handle thousands of connections simultaneously without threads.

**Q: What's the difference between `proxy_pass` with and without trailing slash?**
> `proxy_pass http://backend` passes the full URI. `proxy_pass http://backend/` strips the location prefix.

**Q: How do you do zero-downtime deployments?**
> Blue-green with upstream switching + `nginx -s reload`. Or canary deployments with `split_clients`.

**Q: What is auth_request?**
> A subrequest to an auth endpoint before serving the main request. If auth returns non-200, Nginx rejects the request.

**Q: How do WebSockets work through Nginx?**
> Upgrade and Connection headers trigger HTTP → WebSocket protocol upgrade. Use `ip_hash` for sticky sessions.

**Q: What does return 444 do?**
> Nginx-specific: closes TCP connection immediately with no response. Used for blocking bad actors with zero bandwidth waste.

**Q: What is the variable trick for proxy_pass in Kubernetes?**
> Using `set $var "hostname"; proxy_pass http://$var` forces Nginx to re-resolve DNS at runtime instead of caching at startup.

**Q: What is OCSP stapling?**
> Nginx pre-validates the SSL certificate with the CA and caches the result. Clients get the validation stapled to the handshake — faster TLS negotiation.

**Q: What is mTLS?**
> Mutual TLS — both client and server present certificates. Used for service-to-service auth in microservices. Prevents unauthorized services from calling each other.

**Q: How do you find slow endpoints in production?**
> JSON logs + parse `upstream_response_time`. Group by URI, sort by average. Or watch `slow.log` with conditional logging.

---

*Built with 💉 for the MedEx stack — and every interview room you walk into.*
