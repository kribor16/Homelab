### Installed
- **Proxmox VE** on the ASUS PN50 (hypervisor for the web server, services and Snort IDS VMs)
- **Ubuntu Server 24.04** on the ThinkCentre (hostname `siem`, planned log/SIEM server)
- Management laptop connected to the lab switch via a USB-to-Ethernet adapter

### Network
Management subnet `10.0.10.0/24`:

| Host            | Role                | IP           |
|-----------------|---------------------|--------------|
| PN50 (Proxmox)  | Hypervisor          | 10.0.10.10   |
| ThinkCentre     | SIEM / log server   | 10.0.10.11   |
| Laptop          | Management          | 10.0.10.12   |

- Static IPs, no default gateway yet (lab is offline until the router is configured)
- VMs will live in a separate server subnet

### Next
- Segment the network with VLANs: keep management (`10.0.10.0/24`) separate from a
  dedicated server VLAN for the VMs, with routing and firewall rules between them
- Configure the MikroTik Chateau LTE7 as the lab's gateway (SIM on the way)
