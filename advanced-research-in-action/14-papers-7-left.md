
# Favorite Topics And Papers

7 catagory each 2 paper = 14 papers ...

1. Zero-trust Security Implementation
    - (https://doi.org/10.6028/NIST.SP.800-207) Zero Trust Architecture
    - (https://doi.org/10.6028/NIST.SP.1800-35) Implementing a Zero Trust Architecture

2. Identity-Based Network Security with SPIFFE/SPIRE
    - (https://dl.acm.org/doi/10.1145/3697090.3697108) IT-SPIRE: Improving the Resilience of the SPIFFE/SPIRE Architecture with an Intrusion-Tolerant Server
    - (https://dl.acm.org/doi/10.1145/3697090.3698036) Multi-Platform and Vault-Free Attestation of Confidential VMs

3. Network Observability and Accessibility with Cilium
    - (https://doi.org/10.1109/ACCESS.2023.3281480) eBPF: A New Approach to Cloud-Native Observability, Networking and Security for Current (5G) and Future Mobile Networks (6G and Beyond)

    - (https://doi.org/10.35784/jcsi.7110) The Impact of Using eBPF Technology on the Performance of Networking Solutions in a Kubernetes Cluster

4. eBPF-Based Network Observability
    - (https://doi.org/10.1109/ACCESS.2022.3202644) A Control Plane Enabling Automated and Fully Adaptive Network Traffic Monitoring With eBPF
    - (https://doi.org/10.1109/NFV-SDN61811.2024.10807468) P4NetIntel: End-to-End Network Telemetry with eBPF and XDP

5. eBPF-Based Network Security Applications
    - (https://doi.org/10.1007/s10207-026-01326-x) eBPF-based cybersecurity mechanisms: A Systematic Literature Review
    - (https://doi.org/10.1016/j.jnca.2021.103283) Design and Implementation of an Intrusion Detection System by Using Extended BPF in the Linux Kernel

6. Blockchain Applications in Network Security
    - (https://doi.org/10.1080/08874417.2021.1995914) Blockchain for Cybersecurity: Systematic Literature Review and Classification
    - (https://doi.org/10.1016/j.dcan.2019.01.005) A Systematic Literature Review of Blockchain Cyber Security

7. Process Security Applications with Tetragon
    - (https://doi.org/10.1109/ACCESS.2025.3605432) An In-Depth Analysis of eBPF-Based System Security Tools in Cloud-Native Environments
    - (https://doi.org/10.3390/electronics14061208) Detecting Cryptojacking Containers Using eBPF-Based Security Runtime and Machine Learning

# Papers

## 1.1 (https://doi.org/10.6028/NIST.SP.800-207) Zero Trust Architecture

This paper is about how traditional security models are insufficient for modern new environments. Zero Trust assumes that no one should be trusted automatically (such as user, device, application or network ...)
Zero Trust also introduces several important components:
- Policy Engine
- Policy Administrator
- Policy Endforcement Point

In this paper also talks about different deployment models and approaches for implementing Zero Trust in new modern infrastructures!

## 1.2 (https://doi.org/10.6028/NIST.SP.1800-35) Implementing a Zero Trust Architecture

This paper is about practical approaches for implementing Zero Trust Architecture in new modern (enterprise) environments. It shows how different security technologies can be used and integrated to provide secure access to distributed resources!
It is about real and in action principal and approaches for implementing Zero Trust Architecture into the infrastructure.
It also talks about combining technologies for implementaion of the Architecture pillars!

## 2.1 (https://dl.acm.org/doi/10.1145/3697090.3697108) IT-SPIRE: Improving the Resilience of the SPIFFE/SPIRE Architecture with an Intrusion-Tolerant Server

This paper reviews security and availability challenges in the SPIFFE/SPIRE workload identity architecture. In this article introduces SPIRE which is responsible for issuing and managing cryptographic identities for workloads operating in dynamic and heterogeneous environments (This is kinda the internet definition of the SPIFFE technology).
In this article reviews that some critical SPIRE components are fully trusted and this makes them potential single points of failure (writer tries to look funny!).

## 2.2 (https://dl.acm.org/doi/10.1145/3697090.3698036) Multi-Platform and Vault-Free Attestation of Confidential VMs

this paper presents a new approach for performing remote attestation of Confidential Virtual Machines (CVMs) accross different cloud providers and hardware platforms. it addresses the challenges of verifying workload integrity in environments that use different Trusted Execution Environment (TEE).

The Proposed architecture extends SPIFFE and its reference implementation which is SPIRE! to support confidential workloads.

The Authors introduce a new SPIRE Node Attestor plugin for Intel Trust Domain Extentions (TDX). This plugin can be combined with existing attestation mechanisms, including AMD SEV-SNP, to support heterogeneous infrastructure.

Another important contribution is the Secret Credential Composer, which provides cryptographic keys during the SPIRE attestation process without requiring an external secret management system such as HashiCorp Vault.


## 3.1 (https://doi.org/10.1109/ACCESS.2023.3281480) eBPF: A New Approach to Cloud-Native Observability, Networking and Security for Current (5G) and Future Mobile Networks (6G and Beyond)

This paper explores how Extended Berkeley Packet Filter (eBPF) can improve networking, security, and observability in modern cloud-native environments. It also explains the role of eBPF in Kubernetes-based infrastructure and mobile communication networks. 

The authors introduce an eBPF-based platform called Sauron, designed to dynamically load custom programs into the operating system kernel (This is what eBPF is made for). This naturally enables real-time monitoring of network traffic, performance metric, and resource consumption (boring part) it also supports runtime security by detecting and responding to unauthorized access to cload-native resources (a little hotter part).


## 3.2 (https://doi.org/10.35784/jcsi.7110) The Impact of Using eBPF Technology on the Performance of Networking Solutions in a Kubernetes Cluster

This paper explores how eBPF technology affects networking performance in Kubernetes clusters(They want to say it is ok...). They compared traditional iptables-based networking configuration and eBPF-based solution using Cilium (another new fun tech which also implements SPIFFE if you want to ....) ....
evaluation is focused on these performance metrics:
- network throughput
- latency
- CPU utilization
- Memory Consumption

Result is not fun! in unloaded (light weight) scenarios; iptables-based networking can acheive better results with throughput and latency, however (cool part!) under higher workloads, eBPF-based configuration wins in resource utilization and latency!


## 4.1 (https://doi.org/10.1109/ACCESS.2022.3202644) A Control Plane Enabling Automated and Fully Adaptive Network Traffic Monitoring With eBPF

This papaer introduces an automated and adaptive network traffic monitoring architecture based on eBPF. They propose a control plane that dynamically manages eBPF programs and adapts traffic feature extraction accordint to monitoring requirements(seems imaginary to me ...). They separated monitoring logic from underlying data plane; this allows users to define which network traffic feature they need for monitoring the net!

This article is saying that eBPF has great potential for setting up a dynamic control plane with real-time eBPF program updates which is supported by eBPF by nature ...

This is the future!


## 4.2 (https://doi.org/10.1109/NFV-SDN61811.2024.10807468) P4NetIntel: End-to-End Network Telemetry with eBPF and XDP

they introduced P4NetIntel as a network telemetry architecture designed to provide end-to-end visibility into network flows(hmmmm! not funny). they say that traditional network observability tools usually requires setting up separate infrastructure or modify the application while they do this without that!
They spend a lot of money (about the worth of men blood) for the experiment on a P4 software and NVIDIA Mellanox ... hardware.
And they are proud of the result having low latency and minimal request impact 🤣🤣🤣🤣

(definitely not a good paper!)


## 5.1 (https://doi.org/10.1007/s10207-026-01326-x) eBPF-based cybersecurity mechanisms: A Systematic Literature Review

this paper reviews some cybersecurity mechanisms implemented using eBPF.
they reviewed so many papers between 2018 and 2026 and classified the solutions into these 7 domains:
- DDos mitigation (Cool!)
- Intrusion detection
- IoT Security
- Container Security (I think Mostly used here)
- microservice protection (no Idea!)
- networking
- security tools

They discussed eBPF integration with ML, XDP and SmartNIC technologies!
But limitations related to kernel compatibility, scalibility, verifier restrictions and deployment Complexity are issued too !


## 5.2 (https://doi.org/10.1016/j.jnca.2021.103283) Design and Implementation of an Intrusion Detection System by Using Extended BPF in the Linux Kernel

IDS: Intrusion Detection System (looks fun! seems imposible ....)
They wanted to implement IDS using eBPF because they thaught it had lower cost compared to traditional IDSs.

That's all!


## 6.1
## 6.2
## 7.1
## 7.2
