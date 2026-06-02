# Holberton School - Networking Basics

## Description

This project covers the fundamentals of computer networking, including the OSI model, types of networks, MAC and IP addresses, TCP/UDP protocols, and basic network diagnostic tools.

## Directory: basics_0

### Tasks

#### 0. OSI Model
Answers questions about the OSI (Open Systems Interconnection) model — a conceptual framework describing the layered communication functions of a telecommunication system.

#### 1. Types of Network
Covers the differences between LAN (Local Area Network), WAN (Wide Area Network), and the Internet.

#### 2. MAC and IP Address
Explains the roles of MAC addresses (unique hardware identifiers) and IP addresses (logical network identifiers).

#### 3. UDP and TCP
Compares the two main transport protocols:
- **TCP**: Reliable, connection-oriented, slower
- **UDP**: Faster, connectionless, may lose data

#### 4. TCP and UDP Ports
A Bash script that displays all listening network ports along with the PID and program name associated with each socket.

**Usage:**
```bash
sudo ./4-TCP_and_UDP_ports
```

#### 5. Is the Host on the Network
A Bash script that uses ICMP (ping) to check if a host is reachable on the network.

**Usage:**
```bash
./5-is_the_host_on_the_network 8.8.8.8
```

## Directory: what_happens_when_your_type_google_com_in_your_browser_and_press_enter

A blog-post project explaining the full journey of a web request, from
keystroke to rendered page.

### Tasks

#### 0. What happens when... — blog post
A blog post (published on Medium or LinkedIn) explaining what happens when you
type `https://www.google.com` in your browser and press Enter. It covers the
DNS request, TCP/IP, the firewall, HTTPS/SSL, the load balancer, the web
server, the application server, and the database.

**File:** [`0-blog_post`](./what_happens_when_your_type_google_com_in_your_browser_and_press_enter/0-blog_post) — contains the article and the published URL.

#### 1. Everything's better with a pretty diagram
A schema illustrating the flow of the request: DNS resolution, the request
hitting the server IP on the appropriate port, encrypted traffic, the firewall,
load balancing, the web server serving the page, the application server
generating it, and the application server requesting data from the database.

**File:** [`1-what_happen_when_diagram`](./what_happens_when_your_type_google_com_in_your_browser_and_press_enter/1-what_happen_when_diagram) — contains the diagram image URL and a reference layout.

## Author

Holberton School Student
