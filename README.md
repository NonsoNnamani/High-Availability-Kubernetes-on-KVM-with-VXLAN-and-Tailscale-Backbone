# High‑Availability Kubernetes on KVM with VXLAN & Tailscale Backbone

A fully isolated, production‑grade Kubernetes cluster running on KVM virtual machines, interconnected through a custom Layer‑2 VXLAN overlay and secured end‑to‑end with a Tailscale zero‑trust mesh.  
This project showcases advanced platform engineering: virtual networking, HA control‑plane design, automated provisioning, and secure multi‑node communication across distributed environments.

---

## 🚀 Key Features
- High‑availability Kubernetes control plane  
- KVM‑based virtualized infrastructure  
- Layer‑2 VXLAN overlay networking  
- Tailscale zero‑trust mesh backbone  
- Automated provisioning & reproducible builds  
- Isolated, multi‑node cluster topology  
- Platform‑engineering‑grade architecture

---

## 📘 Architecture Overview
- Hypervisor: KVM/QEMU  
- Networking: VXLAN (L2 overlays), Linux bridges, routed segments  
- Security: Tailscale (WireGuard), identity‑based access  
- Cluster: Multi‑node HA Kubernetes  
- Automation: Cloud‑init, shell automation, Git‑driven config

---

## 📦 Use Cases
- Homelab platform engineering  
- Kubernetes HA learning environment  
- Virtual networking & overlay experimentation  
- Zero‑trust cluster communication  
- Infrastructure‑as‑Code prototyping
