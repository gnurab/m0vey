<p align="center">
  <img src="assets/m0vey.png" width="100%" alt="m0vey banner">
</p>

<p align="center">
  <strong>Virtualization · Isolation · Privacy</strong>
</p>

<p align="center">
  Experimental research into KVM virtualization and system architecture.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Experimental-white?style=flat-square&logo=github" alt="Status">
  <img src="https://img.shields.io/badge/Platform-Linux-black?style=flat-square&logo=linux" alt="Platform">
  <img src="https://img.shields.io/badge/Virtualization-KVM-gray?style=flat-square" alt="KVM">
  <img src="https://img.shields.io/badge/License-MIT-white?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <a href="#-overview">Overview</a> ·
  <a href="#-research-areas">Research Areas</a> ·
  <a href="#-goals">Goals</a> ·
  <a href="#-requirements">Requirements</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-license">License</a>
</p>

---

### ◈ Overview

**m0vey** is an experimental KVM virtualization research project focused on system architecture, isolation and privacy boundaries.

The project explores the relationship between host environments, guest systems and low-level operating system components.

### ⬡ Research Areas

| Area                 | Description                | Focus                                               |
| :------------------- | :------------------------- | :-------------------------------------------------- |
| `01` Virtualization  | KVM architecture           | How the hypervisor, QEMU and the guest fit together |
| `02` Isolation       | Host and guest boundaries  | What crosses the boundary, and what should not      |
| `03` GPU Passthrough | PCI device assignment      | Handing a physical GPU to the guest via VFIO        |
| `04` Kernel Research | Operating system internals | Kernel subsystems involved in virtualization        |
| `05` Privacy         | System transparency        | What a system reveals about itself                  |

### ◎ Goals

- Understand how KVM-based virtual machines are built from the ground up
- Document where host and guest environments meet and how they are separated
- Study the operating system internals that virtualization depends on
- Make system behaviour transparent and reproducible

### ▣ Requirements

| Component | Requirement                                             |
| :-------- | :------------------------------------------------------ |
| OS        | Linux host                                              |
| CPU       | Hardware virtualization support (Intel VT-x / AMD-V)    |
| IOMMU     | Intel VT-d / AMD-Vi, enabled in UEFI and kernel         |
| Kernel    | KVM modules enabled (`kvm`, `kvm_intel` or `kvm_amd`)   |
| Graphics  | At least one GPU that can be passed through (see below) |

#### GPU setup

m0vey relies on GPU passthrough: a physical GPU is detached from the host and handed to the guest.

| Setup                | Host uses      | Guest receives | Notes                                            |
| :------------------- | :------------- | :------------- | :----------------------------------------------- |
| iGPU + dedicated GPU | Integrated GPU | Dedicated GPU  | Host display stays available                     |
| Two dedicated GPUs   | Secondary GPU  | Primary GPU    | Host display stays available                     |
| Single GPU           | —              | The only GPU   | Host display is unavailable while the guest runs |

With a single GPU, the host releases the adapter when the guest starts and reclaims it when the guest shuts down. During that time the host has no graphical output and is only reachable headless, for example over SSH.

#### Checks

Check whether your CPU supports virtualization:

```bash
grep -Ec '(vmx|svm)' /proc/cpuinfo
```

A result greater than `0` means hardware virtualization is available.

Check whether IOMMU is active:

```bash
sudo dmesg | grep -iE 'iommu|dmar|amd-vi'
```

### ⚙ Development

The project is currently experimental and under development. Interfaces, structure and documentation may change at any time.

### ◷ Roadmap

- [ ] Document the base architecture
- [ ] Publish initial research notes
- [ ] Add setup and usage instructions
- [ ] Provide reproducible test environments

### ✎ Contributing

Ideas, questions and feedback are welcome. Open an issue to start a discussion before submitting larger changes.

### ⚠ Disclaimer

This project is intended for research and educational purposes. It is provided as-is, without any guarantee of stability or fitness for a particular purpose.

### ⚖ License

Distributed under the MIT License.

See [`LICENSE`](LICENSE) for details.

---

<p align="center">
  <sub>Designed &amp; developed by gnurab.</sub>
</p>
