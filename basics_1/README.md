# Networking Basics #1

A collection of Bash scripts for basic network configuration and diagnostics on Ubuntu.

## Scripts

### [0-change_your_home_IP](0-change_your_home_IP)
Configures `/etc/hosts` so that:
- `localhost` resolves to `127.0.0.2`
- `facebook.com` resolves to `8.8.8.8`

**Usage (requires sudo):**
```bash
sudo ./0-change_your_home_IP
```

> **Warning:** This modifies `/etc/hosts`. If you're using your machine daily, revert `localhost` back to `127.0.0.1` after testing or many services will break.

---

### [1-show_attached_IPs](1-show_attached_IPs)
Displays all active IPv4 addresses assigned to the machine's network interfaces.

**Usage:**
```bash
./1-show_attached_IPs
```

**Example output:**
```
10.0.2.15
127.0.0.1
```

---

### [2-port_listening_on_localhost](2-port_listening_on_localhost)
Opens a listening socket on port 98 of localhost. Any text sent to it (e.g. via `telnet`) is printed to stdout.

**Usage (requires sudo):**
```bash
sudo ./2-port_listening_on_localhost
```

Connect from another terminal:
```bash
telnet localhost 98
```

Useful for debugging socket connections and firewall rules.

---

## Repository

- **GitHub:** holbertonschool-network
- **Directory:** basics_1
