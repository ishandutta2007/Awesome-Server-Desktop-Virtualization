# Awesome-Server-Desktop-Virtualization

# Top Server & Desktop Virtualization Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Type-1 Hypervisors, KVM/Xen Virtualization, Virtual Desktop Infrastructure (VDI), Cloud Desktops (DaaS), MicroVMs & Remote Desktop Gateways*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **Server & Desktop Virtualization**. These platforms abstract physical compute, storage, and networking to run isolated virtual machines (VMs), enterprise hypervisor clusters, Virtual Desktop Infrastructure (VDI), Desktop-as-a-Service (DaaS), and ultra-fast microVMs across data centers, private clouds, and remote endpoints.

**Examples** include Oracle Virtualization, VMware vSphere, Citrix Virtual Apps and Desktops, Microsoft Hyper-V, Nutanix AHV, Proxmox VE, Red Hat Virtualization, Parallels RAS, AWS WorkSpaces, and Azure Virtual Desktop (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Type-1 hypervisor suites, KVM/QEMU virtualization engines, Kubernetes-native VM orchestration, self-hosted VDI and browser-based remote desktop gateways, and lightweight microVM runtimes — ideal for virtualization architects, sysadmins, cloud engineers, and VDI administrators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Virtualization (Oracle Linux KVM & VirtualBox Enterprise)](https://oracle.com)**  
  Enterprise server and desktop virtualization portfolio combining Oracle Linux KVM, Oracle Linux Virtualization Manager, and Oracle VM VirtualBox.

- **[VMware vSphere & Omnissa Horizon (formerly VMware Horizon)](https://vmware.com)**  
  Industry-standard enterprise server virtualization hypervisor (ESXi/vCenter) paired with enterprise Virtual Desktop Infrastructure (VDI) and app publishing.

- **[Citrix Virtual Apps and Desktops (Citrix DaaS)](https://citrix.com)**  
  Enterprise VDI and Desktop-as-a-Service platform delivering secure Windows/Linux virtual desktops and applications over the HDX protocol across hybrid clouds.

- **[Microsoft Hyper-V & Windows Server Virtualization](https://microsoft.com)**  
  Native Type-1 hypervisor built into Windows Server and Windows Pro/Enterprise for hosting isolated virtual machines, failover clusters, and private clouds.

- **[Nutanix AHV (Acropolis Hypervisor) & Frame](https://nutanix.com)**  
  Enterprise hyperconverged infrastructure (HCI) hypervisor and cloud DaaS platform offering one-click VM management, storage virtualization, and browser-based desktops.

- **[Proxmox VE (Enterprise Subscription & Support)](https://proxmox.com)**  
  Enterprise-supported open-source virtualization management platform unifying KVM virtual machines, LXC containers, Ceph storage, and high-availability clustering.

- **[Red Hat OpenShift Virtualization (successor to Red Hat Virtualization)](https://redhat.com)**  
  Enterprise hybrid virtualization platform powered by KubeVirt enabling organizations to run and manage traditional VMs alongside containers on OpenShift.

- **[Parallels RAS (Remote Application Server)](https://parallels.com)**  
  All-in-one VDI and application delivery solution simplifying remote Windows desktop and application publishing across on-premise and cloud infrastructures.

- **[Amazon WorkSpaces](https://amazon.com)**  
  Fully managed, persistent cloud Desktop-as-a-Service (DaaS) enabling organizations to provision Windows and Linux virtual desktops globally on AWS.

- **[Azure Virtual Desktop (AVD)](https://microsoft.com)**  
  Cloud VDI service on Microsoft Azure providing multi-session Windows 11/10 virtual desktops, RemoteApp streaming, and Microsoft 365 optimization.

## Open-Source GitHub Projects

- **[Proxmox Virtual Environment (`proxmox/pve-manager`)](https://github.com)**  
  Leading open-source Type-1 server virtualization platform integrating KVM hypervisor, LXC Linux containers, software-defined storage, backup, and web-based HA cluster management.

- **[QEMU](https://github.com)**  
  Foundational open-source generic machine emulator and virtualizer powering hardware-assisted KVM virtualization across x86, ARM, RISC-V, and PowerPC architectures.

- **[libvirt](https://github.com)**  
  Industry-standard open-source virtualization API, daemon, and management toolkit abstracting KVM, QEMU, Xen, LXC, and Bhyve across Linux and UNIX hosts.

- **[KubeVirt](https://github.com)**  
  CNCF incubating Kubernetes add-on that enables teams to run, schedule, and manage traditional Virtual Machines side-by-side with containers on Kubernetes clusters.

- **[Harvester (SUSE)](https://github.com)**  
  Modern, cloud-native open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn as a VMware vSphere/Nutanix alternative.

- **[XCP-ng](https://github.com)**  
  Turnkey, enterprise-ready open-source Type-1 hypervisor based on the Xen Project (originating from Citrix XenServer) with live migration and storage pooling.

- **[Xen Orchestra](https://github.com)**  
  Modern web-based management, backup, and continuous replication interface purpose-built for administering XCP-ng and Citrix Hypervisor pools.

- **[oVirt](https://github.com)**  
  Enterprise-grade open-source distributed virtualization management platform (upstream for Red Hat Virtualization) managing large-scale KVM clusters and storage domains.

- **[Apache CloudStack](https://github.com)**  
  Mature open-source IaaS cloud orchestration platform managing massive pools of KVM, VMware, and XCP-ng hypervisors with multi-tenancy, VPCs, and self-service portals.

- **[OpenNebula](https://github.com)**  
  Flexible open-source cloud and edge virtualization platform uniting KVM VMs, LXD containers, and Firecracker microVMs in a single lightweight orchestrator.

- **[Incus (Linux Containers / LXD Fork)](https://github.com)**  
  Modern, community-led open-source system container and virtual machine manager offering a unified CLI/REST API for lightweight QEMU VMs and system containers.

- **[Oracle VM VirtualBox (Open Source Edition)](https://github.com)**  
  Popular cross-platform open-source Type-2 desktop hypervisor enabling developers and IT teams to run Windows, Linux, macOS, and BSD guest VMs on workstations.

- **[UTM](https://github.com)**  
  Open-source macOS and iOS virtual machine host built on QEMU and Apple Virtualization.framework for running ARM and x86 operating systems seamlessly.

- **[Apache Guacamole](https://github.com)**  
  Clientless open-source remote desktop gateway supporting VNC, RDP, and SSH directly inside any HTML5 web browser—ideal for self-hosted VDI portals.

- **[Kasm Workspaces (Open-Source Core / Community)](https://github.com)**  
  Containerized open-source VDI and browser-isolation streaming ecosystem delivering on-demand Linux desktops and browsers via WebRTC (`KasmVNC`).

- **OpenUDS (Universal Desktop Services)**  
  Open-source multi-platform VDI connection broker supporting KVM, Proxmox, oVirt, OpenNebula, and cloud providers with RDP, SPICE, and HTML5 access.

- **[SPICE (Simple Protocol for Independent Computing Environments)](https://freedesktop.org)**  
  Open-source remote display protocol engineered specifically for virtualized desktops, providing rich audio, video, USB redirection, and multi-monitor support.

- **[FreeRDP](https://github.com)**  
  Leading open-source implementation of the Remote Desktop Protocol (RDP) powering Linux VDI clients, thin clients, and remote application streaming.

- **[Firecracker](https://github.com)**  
  AWS's open-source virtualization technology written in Rust that launches secure, minimal-overhead microVMs in milliseconds for cloud-native multi-tenant workloads.

- **[Cloud Hypervisor](https://github.com)**  
  Linux Foundation open-source Virtual Machine Monitor (VMM) written in Rust atop KVM/MSHV focusing on modern cloud workloads, GPU passthrough, and low attack surface.

### Additional Strong Open-Source Options

- **[Cockpit (`cockpit-project/cockpit` + `cockpit-machines`)](https://github.com)** for a clean, lightweight web UI to manage libvirt/KVM virtual machines directly on Linux servers.
- **[Virt-Manager (`virt-manager/virt-manager`)](https://github.com)** for the classic open-source desktop GUI for creating, configuring, and viewing KVM/QEMU virtual machines over libvirt.
- **[Sunshine + Moonlight](https://github.com)** for ultra-low-latency, GPU-accelerated open-source remote desktop and 3D/CAD workstation streaming (Parsec/Citrix HDX alternative).
- **[RustDesk](https://github.com)** for a fast, self-hosted open-source remote desktop access tool with end-to-end encryption for virtual desktops and endpoints.
