<html><body>
<!--StartFragment--><h2><span>Overview</span></h2><p><span>This repository documents the configuration, deployment, and management of my OPNsense-powered home lab. As part of my hands on preparation for the CompTIA Network+ and Cisco CCNA certifications, I am building a small business style network using OPNsense, a TP-Link managed switch, a Windows 11 Pro workstation, a Windows Server system, and a PlayStation 5. The project provides practical experience with VLANs, firewall management, inter VLAN routing, IPv4 subnetting, and enterprise network documentation.</span></p><h2><span>Lab Objectives</span></h2><ul data-spread="false"><li><span>Deploy OPNsense as the primary firewall and router.</span></li><li><span>Configure VLANs for network segmentation.</span></li><li><span>Implement DHCP services for each VLAN.</span></li><li><span>Configure firewall rules to control traffic between VLANs.</span></li><li><span>Configure inter VLAN routing.</span></li><li><span>Connect a TP-Link managed switch using 802.1Q trunking.</span></li><li><span>Practice IPv4 subnetting and address planning.</span></li><li><span>Document all configurations and changes.</span></li></ul><h2><span>Network Topology</span></h2><pre dir="ltr"><code dir="ltr"><span>Internet
    │
ISP Modem / ONT
    │
OPNsense Firewall
    │
TP-Link Managed Switch
    ├── Windows 11 Pro Desktop
    ├── Windows Server
    └── PlayStation 5</span></code></pre><h2><span>VLAN Plan</span></h2>
VLAN | Name | Purpose | Subnet
-- | -- | -- | --
10 | Management | Network infrastructure | 192.168.10.0/24
20 | Workstation | Windows 11 Pro Desktop | 192.168.20.0/24
30 | Server | Windows Server | 192.168.30.0/24
40 | Gaming | PlayStation 5 | 192.168.40.0/24

<h2><span>Repository Structure</span></h2><pre dir="ltr"><code dir="ltr"><span>.
├── docs/
│   ├── topology.md
│   ├── vlans.md
│   ├── firewall-rules.md
│   ├── dhcp.md
│   ├── dns.md
│   ├── switch-config.md
│   ├── active-directory.md
│   ├── troubleshooting.md
│   └── changelog.md
│
├── diagrams/
│   ├── network-topology.png
│   └── vlan-layout.drawio
│
├── backups/
│   ├── opnsense/
│   └── tp-link/
│
└── README.md</span></code></pre><h2><span>Certifications</span></h2><ul data-spread="false"><li><span>CompTIA Network+</span></li><li><span>Cisco CCNA</span></li></ul><p><span>This repository documents my progress as I develop practical networking, systems administration, and documentation skills through a hands on home lab that simulates a small business network.</span></p><!--EndFragment-->
</body>
</html>