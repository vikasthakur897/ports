# Ports 

> A clean, visual, and practical README listing important network ports and a simple UI-style visual representation to help developers, sysadmins, and students understand common ports quickly.

---

## Table of contents

1. [Quick Overview](#quick-overview)
2. [Visual UI - Network & Ports Diagram (Mermaid)](#visual-ui---network--ports-diagram-mermaid)
3. [Most Common Ports (Selected)](#most-common-ports-selected)
4. [TCP vs UDP — Quick Rules](#tcp-vs-udp--quick-rules)
5. [How to inspect ports on your machine](#how-to-inspect-ports-on-your-machine)
6. [Example firewall rules (ufw / iptables / nft)](#example-firewall-rules-ufw--iptables--nft)
7. [Minimal web-style UI mockup (ASCII + Markdown)](#minimal-web-style-ui-mockup-ascii--markdown)
8. [License & Attribution](#license--attribution)

---

## Quick Overview

This README highlights commonly used TCP/UDP ports and provides a small visual UI-style diagram to show how clients, firewalls, and services map to ports. Use this as a cheat-sheet or starter README for projects that need a ports reference.

---

## Visual UI - Network & Ports Diagram (Mermaid)

```mermaid
flowchart LR
  subgraph Internet
    Client[Client Browser / App]
  end

  subgraph Perimeter
    FW[Firewall / NAT]
  end

  subgraph Host[Server Host / VM]
    Web[Web Server\n(80 HTTP / 443 HTTPS)]
    SSH[SSH\n(22)]
    DB[Database\n(5432 PostgreSQL\n3306 MySQL)]
    Cache[Redis / Memcached\n(6379 / 11211)]
    MQ[Message Broker\n(5672 RabbitMQ)]
  end

  Client -->|HTTP 80 / HTTPS 443| FW
  FW -->|forward:80,443| Web
  FW -->|forward:22 (admin)| SSH
  Web --- DB
  Web --- Cache
  Web --- MQ

  classDef server fill:#f3f4f6,stroke:#0366d6,stroke-width:1px;
  class Web,SSH,DB,Cache,MQ server;
```

> Tip: Many repository viewers and Markdown renderers (GitHub, GitLab, VS Code with Mermaid plugin) will render the diagram. If yours does not, use an online Mermaid live editor or convert to an image.

---

## Most Common Ports (Selected)

|   Port |  Proto  | Service / Use     | Notes                                       |
| -----: | :-----: | :---------------- | :------------------------------------------ |
| 20, 21 |   TCP   | FTP               | File transfer (active/passive complexities) |
|     22 |   TCP   | SSH               | Secure remote shell & tunneling             |
|     23 |   TCP   | Telnet            | Insecure remote shell — avoid               |
|     25 |   TCP   | SMTP              | Mail transfer (server-to-server)            |
|     53 | UDP/TCP | DNS               | Domain name resolution (UDP most common)    |
| 67, 68 |   UDP   | DHCP              | Bootstrap IP addressing                     |
|     69 |   UDP   | TFTP              | Tiny FTP — rarely used                      |
|     80 |   TCP   | HTTP              | Web (insecure)                              |
|    110 |   TCP   | POP3              | Mail retrieval (legacy)                     |
|    123 |   UDP   | NTP               | Time sync                                   |
|    143 |   TCP   | IMAP              | Email retrieval (richer than POP3)          |
|    161 |   UDP   | SNMP              | Monitoring                                  |
|    443 |   TCP   | HTTPS             | Secure web (TLS)                            |
|    445 |   TCP   | SMB               | Windows file & printer sharing              |
|    514 |   UDP   | Syslog            | Centralized logging (legacy)                |
|    587 |   TCP   | SMTP (Submission) | Client -> server submission (TLS)           |
|    631 |   TCP   | IPP               | Printing                                    |
|    993 |   TCP   | IMAPS             | IMAP over TLS                               |
|    995 |   TCP   | POP3S             | POP3 over TLS                               |
|   1194 | UDP/TCP | OpenVPN           | Common VPN port (configurable)              |
|   1433 |   TCP   | MSSQL             | Microsoft SQL Server                        |
|   1521 |   TCP   | Oracle DB         | Oracle listener                             |
|   2049 | TCP/UDP | NFS               | Network file system                         |
|   3306 |   TCP   | MySQL / MariaDB   | Widely used DB                              |
|   3389 |   TCP   | RDP               | Windows Remote Desktop                      |
|   5432 |   TCP   | PostgreSQL        | Widely used DB                              |
|   5672 |   TCP   | AMQP / RabbitMQ   | Message queuing                             |
|   5900 |   TCP   | VNC               | Remote desktop (VNC)                        |
|   6379 |   TCP   | Redis             | In-memory datastore                         |
|  27017 |   TCP   | MongoDB           | NoSQL DB                                    |

> This is a curated subset — full lists contain thousands of registered ports.

---

## TCP vs UDP — Quick Rules

* **TCP**: connection-oriented, reliable, ordered (e.g., HTTP, SSH, SMTP).
* **UDP**: connectionless, lower-overhead, no guaranteed delivery (e.g., DNS, NTP, DHCP, real-time media).

When in doubt, check the service documentation or `IANA port registry`.

---

## How to inspect ports on your machine

### Linux

* `ss -tuln` — show listening TCP & UDP ports
* `sudo ss -tunap` — show processes attached to sockets
* `netstat -tulpen` (older systems)

### macOS

* `lsof -i -P -n | grep LISTEN`
* `netstat -anv | grep LISTEN`

### Windows (PowerShell)

* `Get-NetTCPConnection -State Listen`
* `netstat -ano | findstr LISTEN` and map PID with `Get-Process -Id <PID>`

---

## Example firewall rules (ufw / iptables / nft)

### UFW (Ubuntu simple)

```bash
# allow SSH
sudo ufw allow 22/tcp
# allow HTTP & HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
# block a port
sudo ufw deny 3306/tcp
```

### iptables (classic)

```bash
# Allow established
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
# Drop MySQL from public
sudo iptables -A INPUT -p tcp --dport 3306 -j DROP
```

### nft (modern Linux)

```bash
nft add table inet myfilter
nft add chain inet myfilter input { type filter hook input priority 0; policy drop; }
nft add rule inet myfilter input ct state established,related accept
nft add rule inet myfilter input tcp dport 22 accept
nft add rule inet myfilter input tcp dport 80 accept
nft add rule inet myfilter input tcp dport 443 accept
```

---

## Minimal web-style UI mockup (ASCII + Markdown)

This section contains a minimal UI mockup you can paste into a Markdown README or a simple static site. It shows a left navigation (services) and right panel (selected port details).

```
+-------------------------------------------------------------+
| Ports UI - [Services]            | [Details]                 |
|-------------------------------------------------------------|
| [HTTP 80]                        | Service: HTTP             |
| [HTTPS 443]                      | Protocol: TCP             |
| [SSH 22]                          | Typical Use: Web traffic  |
| [Postgres 5432]                  | How to test: curl, ss     |
| [MySQL 3306]                     | Security: firewall + auth |
+-------------------------------------------------------------+
```

### HTML snippet (for a README or docs site)

```html
<div style="display:flex; gap:24px;">
  <aside style="width:220px; padding:12px; border:1px solid #ddd; border-radius:8px;">
    <h3>Services</h3>
    <ul>
      <li>HTTP — 80</li>
      <li>HTTPS — 443</li>
      <li>SSH — 22</li>
      <li>Postgres — 5432</li>
    </ul>
  </aside>
  <main style="flex:1; padding:12px; border:1px solid #eee; border-radius:8px;">
    <h2>Selected: HTTPS (443)</h2>
    <p>Used for secure web traffic (TLS). Check: <code>ss -tuln | grep 443</code></p>
  </main>
</div>
```

---

## License & Attribution

This file is provided under the MIT license — feel free to reuse and adapt for internal docs and cheat-sheets.

---

*Generated by your assistant — ask me to add more ports, export as PDF, or convert the Mermaid diagram to an image.*
