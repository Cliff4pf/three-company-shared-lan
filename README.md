# Shared office network design
Secure, segmented network design for three small companies sharing one office and one ISP connection.

**Problem**: Three small companies share an office and sit on the same flat LAN, connected wirelessly, with internet from a single ISP. Nothing separates them, so any device can see any other device. There is a need to logically separate the companies and to protect the network from both internal and external threats.

**Current environment**
| ITEM               |   DETAIL
|--------------------|-----------------------------------  
| Users              |	3 companies, 1 main desktop each, plus staff phones and some laptops              
|--------------------|-----------------------------------
| Internet           |  One ISP line, 40 Mbps (assumed; to be confirmed with the ISP)
|--------------------|-----------------------------------
| Network Gear        |  One ISP-supplied all-in-one router / access point / switch
|--------------------|-----------------------------------
| Shared resources   | One printer
|--------------------|-----------------------------------
| Power              | A few UPS units
|--------------------|-----------------------------------
| Environment        | 	Airport-area office (possible EMI)

**Requirements**
1. Each company can reach only its own devices and resources.
2. Everyone can print on the shared printer, and nothing else is shared.
Phones and laptops land in the correct company network automatically.
3. The network is protected from outside attacks and from other tenants.
4. The 40 Mbps line is shared fairly so one user cannot starve the others.
5. Critical network gear stays up through short power cuts and power surges prevalent in that environment.

   **Proposed solution**
   
Replace the flat network with a VLAN-segmented design built around a router with a stateful firewall, a managed switch and a VLAN-capable access point. The ISP box is put in bridge mode (or behind the new router) and its Wi-Fi is switched off.
