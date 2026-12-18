# 01 - Introduction to Networking

## 1. What Is Computer Networking?

A computer network is a group of two or more computers or devices connected so they can exchange data and share resources. Devices communicate through wired or wireless connections using agreed rules called network protocols.

Examples of network devices include:
- Desktop computers and laptops
- Servers and virtual machines
- Mobile phones and tablets
- Routers and switches
- Wireless access points
- Printers and IoT devices

A network can be small, such as a home Wi-Fi network, or very large, such as the Internet.

## 2. Why Is Networking Important?

Networking is important because modern applications and IT systems depend on communication between devices and services.

1. **Resource sharing:** Users can share files, printers, storage and applications.
2. **Communication:** Email, messaging, voice and video calls use networks.
3. **Centralised services:** Users can access shared servers, databases and identity services.
4. **Remote access:** Administrators can securely manage systems remotely.
5. **Cloud computing:** Applications communicate with cloud servers, storage and databases.
6. **Scalability:** Organisations can connect more users, systems and locations.
7. **Availability:** Redundant network paths and devices help maintain service availability.

## 3. Basic Components of a Network

| Component | Purpose |
|---|---|
| Client | A device or application that requests a service |
| Server | A system that provides a service or resource |
| Network Interface Card (NIC) | Connects a device to a network |
| Switch | Connects devices within a local network |
| Router | Connects different IP networks |
| Wireless Access Point | Allows wireless devices to connect |
| Modem or ONT | Provides an Internet access interface, depending on technology |
| Transmission Medium | Carries signals through copper, fibre or radio waves |
| Firewall | Controls incoming and outgoing network traffic |
| Protocol | Defines communication rules |

## 4. How Does a Network Work?

Consider a laptop opening a website hosted on a remote server.

1. The user enters a website address in the browser.
2. The device uses DNS to find the IP address associated with the website name.
3. The device checks whether the destination is on its local network.
4. If the destination is remote, the device sends traffic towards its default gateway.
5. Routers forward packets across networks towards the destination.
6. The destination server receives the request and processes it.
7. The server sends a response back to the client.
8. The browser processes the response and displays the website.

The exact communication path depends on routing, DNS, security policies and transport protocols.

## 5. Types of Computer Networks

| Network Type | Full Form | Coverage |
|---|---|---|
| PAN | Personal Area Network | Around an individual |
| LAN | Local Area Network | Home, office or building |
| WLAN | Wireless Local Area Network | Wireless local network |
| MAN | Metropolitan Area Network | City or metropolitan area |
| WAN | Wide Area Network | Large geographic areas |

The Internet is a global interconnection of many networks.

## 6. Network Architecture

Two common network architectures are client-server and peer-to-peer.

### A. Client-Server Architecture

In this architecture, clients request services from servers.

```text
+----------+       Request        +-------------+
|  Client  | -------------------> |   Server    |
| Laptop   |                      | Web Service |
|          | <------------------- |             |
+----------+       Response       +-------------+
```

Examples:
- A browser requesting a web page.
- An application connecting to a database.
- A user accessing files from a file server.

### B. Peer-to-Peer Architecture

In a peer-to-peer network, devices can share resources directly with each other. A device can act as both a requester and a provider.

```text
+----------+ <-----------------> +----------+
|  Peer A  |                     |  Peer B  |
+----------+                     +----------+
      ^                               ^
      |                               |
      +------------+  +---------------+
                   |  |
                +----------+
                |  Peer C  |
                +----------+
```

Peer-to-peer networks are useful for distributed sharing, but require suitable security and management.

## 7. Important Networking Terms

### IP Address

An Internet Protocol (IP) address is a logical address used to identify an interface on an IP network and help deliver packets.

- IPv4 uses 32 bits. Example: `192.168.1.10`
- IPv6 uses 128 bits. Example: `2001:db8::10`

### MAC Address

A Media Access Control (MAC) address identifies a network interface at the data-link layer. Ethernet commonly uses 48-bit MAC addresses.

### Protocol

A protocol is a set of rules that defines how devices communicate.

Examples: TCP, UDP, IP, DNS, HTTP and HTTPS.

### Packet

A packet is a formatted unit of data carried by a network-layer protocol such as IP.

### Bandwidth

Bandwidth is the maximum data-transfer capacity of a network connection. It is usually measured in bits per second (bps).

### Latency

Latency is the time taken for data to travel between endpoints. It is commonly measured in milliseconds (ms).

### Throughput

Throughput is the actual rate of successful data transfer achieved over a period.

### Port

A transport-layer port number helps identify an application or service endpoint on a host.

Examples:
- SSH: TCP port 22
- HTTP: TCP port 80
- HTTPS: TCP port 443

### DNS

The Domain Name System translates domain names into DNS records, including IP address records.

### Default Gateway

A default gateway is a router or Layer 3 device that a host uses to send traffic to destinations outside its local subnet.

## 8. Wired and Wireless Networks

| Wired Network | Wireless Network |
|---|---|
| Uses physical cables such as copper or fibre | Uses radio signals such as Wi-Fi |
| Often provides predictable performance | Performance can vary with interference |
| Common for servers and fixed devices | Useful for mobile devices |
| Requires physical cabling | Requires wireless access points |

Both types require proper addressing, security, capacity planning and monitoring.

## 9. Network Models

Network models help engineers understand how communication is organised.

### OSI Model

The OSI model has seven layers:

1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application

### TCP/IP Model

The TCP/IP model commonly has four layers:

1. Link
2. Internet
3. Transport
4. Application

The OSI and TCP/IP models are explained in detail in their respective topics.

## 10. Common Network Devices

| Device | Main Function |
|---|---|
| Hub | Repeats incoming signals to connected ports |
| Switch | Forwards frames within a LAN using MAC addresses |
| Router | Forwards IP packets between networks |
| Firewall | Applies rules to allow or block traffic |
| Access Point | Connects wireless devices to a network |
| Load Balancer | Distributes requests across backend servers |
| Gateway | Connects networks or systems through a defined interface |

Many modern switches also support Layer 3 routing.

## 11. Basic Networking Commands

These commands help administrators inspect network configuration and connectivity.

### Windows PowerShell / Command Prompt

**1. Display IP configuration**

```powershell
ipconfig
```

**2. Display detailed network configuration**

```powershell
ipconfig /all
```

**3. Test connectivity**

```powershell
ping 8.8.8.8
```

**4. Display the route to a destination**

```powershell
tracert example.com
```

**5. Check DNS resolution**

```powershell
nslookup example.com
```

**6. Display network connections and listening ports**

```powershell
netstat -ano
```

**7. Display the local ARP cache**

```powershell
arp -a
```

### Linux Commands

**1. Display network interfaces**

```bash
ip address
```

**2. Display routing information**

```bash
ip route
```

**3. Test connectivity**

```bash
ping -c 4 8.8.8.8
```

**4. Check DNS resolution**

```bash
dig example.com
```

**5. Display listening TCP and UDP sockets**

```bash
ss -tuln
```

**6. Display the neighbour table**

```bash
ip neigh
```

Some Linux commands may require additional packages. Use `command --help` or the relevant manual page to check available options.

## 12. Real-World Networking Example

When a user opens an online shopping website:

1. The user's device connects through Ethernet or Wi-Fi.
2. DHCP may provide an IP address, subnet information, default gateway and DNS resolver.
3. DNS resolves the website's domain name.
4. The device sends traffic towards the destination using its default gateway when necessary.
5. Routers forward packets across networks.
6. Firewalls and other security controls evaluate traffic.
7. The web server receives the request and returns a response.
8. The browser displays the website.

This example uses addressing, DNS, routing, transport protocols and security controls.

## 13. Networking in DevOps and Cloud Computing

Networking is a foundation of DevOps because applications, containers, pipelines and cloud services must communicate reliably.

Common applications include:

- **Cloud Networking:** VPCs, virtual networks, subnets, route tables and gateways.
- **Application Delivery:** Load balancers distribute incoming requests across application instances.
- **Docker Networking:** Containers communicate through configured networks and published ports.
- **Kubernetes Networking:** Pods, Services, DNS and Ingress provide workload communication.
- **CI/CD:** Build agents communicate with repositories, artifact registries and deployment targets.
- **Monitoring:** Monitoring systems collect metrics and logs from hosts and applications.
- **Remote Administration:** SSH provides secure remote server administration.

Example:

In a three-tier cloud application, a public load balancer receives user traffic, application servers run in private subnets, and the database is isolated from direct Internet access.

## 14. Common Networking Problems

| Problem | Possible Cause | Initial Check |
|---|---|---|
| No Internet access | Gateway, ISP, DNS or firewall issue | Check IP configuration and gateway |
| Website does not open | DNS, routing, TLS or application issue | Test DNS and connectivity |
| Slow network | Congestion or weak Wi-Fi | Check latency and packet loss |
| IP address conflict | Duplicate static IP or DHCP issue | Inspect IP configuration |
| Connection refused | No service listening on the port | Check service and listening port |
| Connection timeout | Firewall or routing problem | Inspect route and firewall rules |

A failure is not always caused by the network. An application, server or remote dependency may also be responsible.

## 15. Basic Network Troubleshooting Method

Follow a structured troubleshooting process.

1. **Identify the issue:** Record the error, affected users, device and time.
2. **Check physical connectivity:** Inspect cables, link lights and Wi-Fi connection.
3. **Check IP configuration:** Verify IP address, subnet, gateway and DNS.
4. **Test local connectivity:** Ping the local gateway where ICMP is permitted.
5. **Test external connectivity:** Test a known external IP address where policy permits.
6. **Check DNS:** Resolve the hostname and inspect the returned records.
7. **Check the route:** Use `tracert` on Windows or `traceroute` on Linux.
8. **Check service ports:** Confirm that the destination service is listening.
9. **Review logs and policies:** Inspect firewall, router, server and application logs.
10. **Verify and document:** Confirm recovery and record the cause and solution.

Note: Some networks block ICMP traffic. A failed ping alone does not prove that a service is unavailable.

## 16. Technical Interview Questions and Answers

**Q1. What is computer networking?**

Computer networking is the connection of two or more devices so they can exchange data and share resources using communication protocols.

**Q2. What is the difference between a switch and a router?**

A switch mainly forwards Ethernet frames within a local network using MAC address information. A router forwards IP packets between different networks using routing information.

**Q3. What is an IP address?**

An IP address is a logical address used by the Internet Protocol to identify an interface and support packet delivery across IP networks.

**Q4. What is a MAC address?**

A MAC address is a link-layer identifier associated with a network interface. It is commonly used for frame delivery on an Ethernet LAN.

**Q5. What is DNS?**

DNS is a distributed naming system that stores records for domain names. It helps clients discover information such as the IP address associated with a hostname.

**Q6. What is the difference between bandwidth and latency?**

Bandwidth describes the capacity of a connection to transfer data per second. Latency describes the time taken for data to travel between endpoints.

**Q7. What is a default gateway?**

A default gateway is the next-hop router a host uses when it sends traffic to destinations for which it has no more specific route.

**Q8. What happens when you enter a website name in a browser?**

The client may first use cached DNS information or query a DNS resolver. It then establishes the required network and transport connection, negotiates TLS for HTTPS, sends an HTTP request and processes the server's response.

**Q9. How would you troubleshoot a system that cannot access the Internet?**

I would check the physical or wireless connection, IP configuration, default gateway, DNS settings, routing and firewall policies. I would test each layer with suitable commands, inspect logs and verify the fix.

**Q10. Why is networking important in DevOps?**

DevOps tools and applications rely on network communication between repositories, build agents, registries, cloud resources, containers, monitoring systems and users. Reliable and secure networking is necessary for successful delivery and operation.

## 17. Quick Revision Notes

- A network connects devices so they can exchange data and share resources.
- LAN covers a limited local area; WAN covers a much larger area.
- IP addresses provide logical addressing.
- MAC addresses are used for link-layer delivery on local networks.
- Switches connect devices within a LAN.
- Routers forward traffic between IP networks.
- DNS resolves domain names into DNS records.
- DHCP can automatically provide network configuration.
- TCP provides reliable, ordered byte-stream transport.
- UDP provides datagram transport without built-in delivery guarantees.
- Bandwidth is capacity; throughput is achieved transfer rate; latency is delay.
- Firewalls enforce network traffic policies.
- Networking is essential for cloud, Docker, Kubernetes and CI/CD.

## 18. Key Takeaways

Computer networking enables communication between devices, applications and cloud services.

A DevOps engineer should understand:
- IP addressing
- Routing and switching
- DNS and DHCP
- TCP and UDP
- Network ports
- Firewalls and security
- Basic network troubleshooting

Learn the concepts first, practise inspection commands in a safe environment, and use evidence from logs and tests when diagnosing problems.

**Troubleshooting habit:**

Check → Investigate evidence → Fix under company policy → Verify recovery → Document the result.

## 19. Practice Tasks

1. Run `ipconfig /all` on Windows or `ip address` on Linux and identify your active network interface.
2. Find your default gateway using `ipconfig` or `ip route`.
3. Run a DNS lookup for `example.com`.
4. Test connectivity to your gateway and a permitted external destination.
5. Display the route to a hostname using `tracert` or `traceroute`.
6. List listening ports using `netstat -ano` or `ss -tuln`.
7. Write down the difference between an IP address, MAC address, port and protocol.
8. Draw a diagram showing a laptop, switch/access point, router, Internet and web server.
