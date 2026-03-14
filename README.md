# docker-net-tools

This image provides a lightweight Alpine Linux toolbox with networking and diagnostics utilities.
Its goal is to run troubleshooting tools from a container, without installing them on your host.

## Usage

### Open a shell in the container

```bash
docker pull git.rwy.pub/pilasguru/docker-net-tools:latest
docker run -it --rm git.rwy.pub/pilasguru/docker-net-tools
```

### Run a single command

```bash
docker run -it --rm git.rwy.pub/pilasguru/docker-net-tools ping 1.1.1.1
docker run -it --rm git.rwy.pub/pilasguru/docker-net-tools mtr 1.1.1.1
docker run -it --rm git.rwy.pub/pilasguru/docker-net-tools nmap -Pn 192.168.1.1
```

### Run commands against host files

```bash
docker run -it --rm -v /etc:/mnt git.rwy.pub/pilasguru/docker-net-tools rg debian /mnt
```

## Installed tools (main commands)

- DNS: `dig`, `nslookup`, `host`
- Connectivity and HTTP: `ping`, `curl`, `nc`
- Routing and interfaces: `ip`, `ifconfig`, `route`, `netstat`, `arp`
- Path and reachability: `mtr`, `traceroute`
- Discovery and scanning: `nmap`
- Packet capture: `tcpdump`
- Crypto/TLS: `openssl`
- Data/text helpers: `jq`, `bat`, `fd`, `rg`
- Certificates store: `ca-certificates`

## Recipes

### 1) DNS lookup

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools dig +short example.com
docker run --rm git.rwy.pub/pilasguru/docker-net-tools nslookup example.com
```

### 2) HTTP connectivity test

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools curl -I https://example.com
```

### 3) TCP port check

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools nc -vz example.com 443
```

### 4) Trace network path

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools traceroute 1.1.1.1
docker run --rm git.rwy.pub/pilasguru/docker-net-tools mtr --report --report-cycles 10 1.1.1.1
```

### 5) Quick host scan

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools nmap -sV -Pn 192.168.1.1
```

### 6) Inspect interfaces and routes

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools ip a
docker run --rm git.rwy.pub/pilasguru/docker-net-tools ip route
```

### 7) Capture packets to a file

```bash
docker run --rm -v "$PWD":/work git.rwy.pub/pilasguru/docker-net-tools \
  tcpdump -i any -w /work/capture.pcap
```

### 8) Parse JSON output

```bash
docker run --rm git.rwy.pub/pilasguru/docker-net-tools \
  sh -lc "curl -s https://ipinfo.io/json | jq ."
```

## License

Licensed under the **WTFPL v2**.

http://www.wtfpl.net/

![WTFPL badge](http://www.wtfpl.net/wp-content/uploads/2012/12/wtfpl-badge-4.png)
