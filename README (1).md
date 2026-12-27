<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Multi-Switch Network with VLANs

**Project Link:** [View Project](https://nextwork.ai/projects/e3c691e2-7df2-45a2-8281-e3733ebd17c1)

**Author:** Sahil Sawant

---

## Project Overview

### Goals and scope

In this project, I'm building a Multi-Switch Network with VLANs using Cisco Packet Tracer, which covers three department VLANs across two Cisco 2960 switches, 802.1Q trunking, LACP EtherChannel, native VLAN configuration, PortFast, BPDU Guard, CDP, and Spanning Tree Protocol, so that I can develop practical skills in enterprise Layer 2 networking, network segmentation, redundancy, security, and troubleshooting

## Setting Up the Lab Environment

### GitHub repository and Packet Tracer workspace

In this step, I'm setting up a multi-switch network topology using two Cisco 2960 switches and multiple PCs, so that I can understand how devices are connected and how different departments communicate through VLANs

## Building the Two-Switch Topology

### Topology design and cabling plan

In this step, I'm setting up the physical network topology using two Cisco 2960 switches and six PCs, connecting each PC through straight-through copper cables and linking both switches with two Ethernet connections, so that I can establish the network infrastructure for VLAN configuration and future LACP EtherChannel implementation.

![Building the Two-Switch Topology](https://nextwork.ai/sahil-sawant/uploads/e3c691e2-7df2-45a2-8281-e3733ebd17c1_2xegh3no)

### Inter-switch EtherChannel port assignments

I connected the inter-switch links using GigabitEthernet ports (Gi0/23 and Gi0/24) on both Cisco 2960 switches, so that I can establish redundant links and configure an LACP EtherChannel

## Configuring VLANs Across Both Switches

### VLAN creation and access port assignments

In this step, I'm creating VLANs 10 (Sales), 20 (HR), 30 (IT), and 99 (Native VLAN) on both Cisco switches and assigning access ports to their respective VLANs, so that I can segment departmental traffic, improve network organization, and prepare the network for secure inter-switch communication.

![Configuring VLANs Across Both Switches](https://nextwork.ai/sahil-sawant/uploads/e3c691e2-7df2-45a2-8281-e3733ebd17c1_7kmxaqbk)

### Native VLAN 99 and trunk hardening rationale

VLAN 99 is used as the Native VLAN because it carries untagged traffic across 802.1Q trunk links, keeping native VLAN traffic separate from regular tagged departmental VLAN traffic

## Deploying the LACP EtherChannel Trunk

### EtherChannel and trunk configuration

In this step, I'm configuring an LACP EtherChannel by bundling FastEthernet 0/23 and 0/24 into a single Port-Channel using active mode on both switches, with trunking, native VLAN 99, and an explicitly allowed VLAN list, so that I can achieve link redundancy, improve bandwidth utilization, and ensure reliable inter-switch communication

![Deploying the LACP EtherChannel Trunk](https://nextwork.ai/sahil-sawant/uploads/e3c691e2-7df2-45a2-8281-e3733ebd17c1_4mdqu1t3)

### Security benefits of a dedicated native VLAN

I configured native VLAN 99 because it handles untagged traffic on the 802.1Q trunk, separates native traffic from departmental VLANs, and helps maintain consistent trunk configuration between both switches

## Verifying Cross-Switch VLAN Connectivity

### IP addressing and connectivity testing

In this step, I'm assigning IP addresses to all six PCs across three departmental VLANs and testing connectivity between devices in the same VLAN across the EtherChannel trunk, so that I can verify Layer 2 communication and understand why inter-VLAN communication requires a Layer 3 device such as a router or Layer 3 switch.

![Verifying Cross-Switch VLAN Connectivity](https://nextwork.ai/sahil-sawant/uploads/e3c691e2-7df2-45a2-8281-e3733ebd17c1_56upbiav)

### Confirming inter-VLAN isolation

The ping failed because the devices belong to different VLANs, and inter-VLAN communication requires a Layer 3 device, such as a router or Layer 3 switch, to route traffic between them.

## Enabling CDP, PortFast, and BPDU Guard

### Layer 2 discovery and access port security

In this step, I'm verifying CDP neighbour discovery between both switches, enabling PortFast and BPDU Guard on access ports, and observing Spanning Tree Protocol root bridge election and port roles, so that I can understand Layer 2 topology discovery, prevent switching loops, and improve network stability and security.

![Enabling CDP, PortFast, and BPDU Guard](https://nextwork.ai/sahil-sawant/uploads/e3c691e2-7df2-45a2-8281-e3733ebd17c1_joj7sb4f)

### Spanning Tree root bridge election

The root bridge for VLAN 10 is SW1 because it has the lowest Bridge ID (BID), which is determined by the bridge priority and MAC address compared with other switches in the VLAN.

## Portfolio Documentation on GitHub

### Documenting the lab for public showcase

In this step, I'm documenting the VLAN configuration, LACP EtherChannel status, trunk settings, CDP neighbour discovery, and Spanning Tree root bridge election, so that I can maintain a clear record of network verification and demonstrate my practical troubleshooting skills in my portfolio
