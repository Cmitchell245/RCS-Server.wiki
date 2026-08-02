<html><body>
<!--StartFragment--><html><head></head><body><h1>OPNsense Home Lab Documentation</h1><h2>Overview</h2><p>This repository documents the configuration, deployment, and management of my OPNsense-powered home lab. The purpose of this project is to gain practical experience with enterprise networking concepts while preparing for the CompTIA Network+ and Cisco CCNA certifications.</p><p>OPNsense serves as the primary router and firewall for the lab, providing network segmentation, VLAN management, firewall policies, DHCP services, and inter-VLAN routing. A TP-Link managed switch extends these VLANs to connected devices through 802.1Q trunking.</p><p>All configurations and changes are documented to build repeatable deployment procedures and reinforce networking concepts through hands-on practice.</p><hr><h1>Lab Objectives</h1><ul><li><p>Deploy OPNsense as the primary firewall and router.</p></li><li><p>Configure multiple VLANs for network segmentation.</p></li><li><p>Implement DHCP services for each VLAN.</p></li><li><p>Configure firewall rules to control traffic between VLANs.</p></li><li><p>Configure inter-VLAN routing.</p></li><li><p>Connect a TP-Link managed switch using 802.1Q trunking.</p></li><li><p>Practice IPv4 subnetting and address planning.</p></li><li><p>Document every configuration change.</p></li></ul><hr><h1>Network Topology</h1><p>Internet</p><p>↓</p><p>ISP Modem / ONT</p><p>↓</p><p>OPNsense Firewall</p><p>↓</p><p>TP-Link Managed Switch</p><p>↓</p><p>Desktop</p><p>Ubuntu Laptop</p><p>PS5</p><hr><h1>VLAN Plan</h1>
VLAN | Name | Purpose | Subnet
-- | -- | -- | --
10 | Management | Network infrastructure | 192.168.10.0/24
20 | Desktop | Main workstation | 192.168.20.0/24
30 | Linux | Ubuntu laptop | 192.168.30.0/24
40 | Gaming | PS5 | 192.168.40.0/24

<hr><h1>Repository Structure</h1><pre><code class="language-text">.
├── docs/
│   ├── topology.md
│   ├── vlans.md
│   ├── firewall-rules.md
│   ├── dhcp.md
│   ├── dns.md
│   ├── switch-config.md
│   ├── troubleshooting.md
│   └── changelog.md
│
├── diagrams/
│   ├── network-topology.png
│   └── vlan-layout.drawio
│
├── backups/
│   ├── opnsense/
│   └── switch/
│
└── README.md
</code></pre><hr><h1>Author</h1><p><strong>Name:</strong> <em>C-MAN2005</em></p><p><strong>Certifications In Progress</strong></p><ul><li><p>CompTIA Network+</p></li><li><p>Cisco CCNA</p></li></ul><p>This repository is part of my ongoing journey toward becoming a Network Administrator by building, documenting, and troubleshooting real-world networking environments.</p></body></html><!--EndFragment-->
</body>
</html>