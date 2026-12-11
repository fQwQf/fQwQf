# fQwQf

> *So, we beat on against the silence*  
> *Scream our lungs out to be heard*  
> *Our soul loud and clear*  
> *I wanna love I wanna be loved*  
> *Walls*  
> *Break the walls in me*  
> — Default, *Can You Hear the Whistle Blow* (Can You Hear the Whistle Blow, 2020)

---

## Overview

I am a student at Wuhan University. My research and development work focuses on the intersection of **operating system kernel architecture** and **cognitive AI systems**:

- **Systems & Architecture:** Modern hybrid kernel design, capability-based security, multi-architecture bring-up (RISC-V, ARM64, x86_64, LoongArch64), and POSIX compatibility.
- **Cognitive Modeling & AI:** Psychology-grounded dual-process cognitive architectures, personality-consistent agent dynamics, and representation engineering.

---

## Highlights

- **Author**, [ACL 2026 Findings](https://github.com/fQwQf/PersonaForge) (*PersonaForge: Psychology-Grounded Role-Playing Agents*)
- **Creator & Lead Developer**, [A20OS](https://github.com/fQwQf/A20OS) (*High-performance hybrid kernel, presented at [AOSCC 2026](https://github.com/fQwQf/a20os-aoscc2026-poster)*)
- **Upstream Contributor**, [Linux Kernel](https://lore.kernel.org/all/?q=f:fQwQf@fqwqf.xyz) (*ASoC, Media, PHY, & HID*), [llama.cpp](https://github.com/ggml-org/llama.cpp), [php-src](https://github.com/php/php-src), [sudo](https://github.com/sudo-project/sudo), [Tailscale](https://github.com/tailscale/tailscale), & [FreeRDP](https://github.com/FreeRDP/FreeRDP)

---

## Featured Systems & Research

### Operating Systems & Low-Level Architecture

#### [A20OS](https://github.com/fQwQf/A20OS) — High-Performance Hybrid Kernel Operating System
*Exploring the architectural boundary between monolithic throughput and capability-secure microkernel isolation.*

- **Hybrid Micro-Architecture:** Performance-critical paths (scheduler, MM, VFS core, page cache, TCP/IP data plane) execute in kernel space for zero-overhead function calls; device drivers (virtio-blk, RTC, input) and file systems (FAT, ext4, ISO9660, NTFS read-only) operate as capability-isolated, crash-restartable user-space services via handles, VMO/VMAR containers, and IPC channels.
- **Dual ABI Ecosystem:** Full compatibility with unmodified upstream `musl` toolchains via Linux ABI, paired with an asynchronous, capability-oriented A20 Native ABI.
- **Multi-Architecture & Cluster Support:** In-tree support for RISC-V, ARM64, x86_64, LoongArch64, and embedded ARMv7-M across 18+ boards; unified distributed runtime spanning MCUs to multiprocessor servers.
- **Presentation:** Featured at [AOSCC 2026](https://github.com/fQwQf/a20os-aoscc2026-poster).

### AI & Cognitive Multi-Agent Systems

#### [PersonaForge](https://github.com/fQwQf/PersonaForge) — ACL 2026 Findings
*A psychology-grounded dual-process architecture for personality-consistent LLM role-playing agents.*

- Proposes a psychology-grounded dual-process cognitive architecture for personality-consistent LLM role-playing agents.
- Bridges formal personality theories with LLM reasoning mechanisms, decoupling explicit role prompts from implicit cognitive-affective processing.

---

## Upstream Contributions

Contributions to foundational systems, kernel subsystems, compilers/runtimes, and open-source infrastructure:

- **[Linux Kernel](https://lore.kernel.org/all/?q=f:fQwQf@fqwqf.xyz)** — Hardware bring-up and error-path fixes across multiple subsystems:
  - *Accepted / Queued in maintainer trees:* ASoC (WCD audio codec IRQ handling), Media/V4L2 (Qualcomm CAMSS & VD55G1 sensor error recovery), and PHY (Qualcomm MIPI CSI-2 timing).
  - *In review:* QSPI/SPI-HID touchpad driver bring-up (DMA isolation, `spi-mem` quad-I/O, fragmented report reassembly) and SoundWire IRQ lifecycle protection.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp/)** — Flash Attention kernel scheduling & backend ops verification
- **[php-src](https://github.com/php/php-src/)** — Zend Optimizer / OPcache (DCE & SCCP optimization passes, runtime diagnostics)
- **[sudo](https://github.com/sudo-project/sudo/)** — Core auth utilities, `cvtsudoers`, and bounds/memory safety
- **[Tailscale](https://github.com/tailscale/tailscale/)** — Linux client & signal lifecycle handling
- **[FreeRDP](https://github.com/FreeRDP/FreeRDP/)** — RemoteFX RLGR entropy encoder pipeline

---

## On the Handle "fQwQf"

The moniker **fQwQf** originates from Italo Calvino’s *Tutte le cosmicomiche* (*The Complete Cosmicomics*), referencing the protean, timeless entity who observes and narrates the universe's evolution across states of matter and epochs.

Structurally, the name embodies specific formal characteristics:
- **Palindrome:** Symmetrical forwards and backwards, denoting an invariant, closed loop.
- **Consonantal composition:** Devoid of vowels, it resists being spoken as a continuous word, requiring each letter to be enunciated individually.
- **Central involution:** The middle "W" (*double V*) embeds a paired glyph within a single character.

Epistemologically, it represents a **non-divine omniscient perspective**—an inquiry that describes reality without invoking transcendent absolutes. In keeping with Calvino's literary method, it defines by negation: drawing rigorous boundaries around the undefined by clarifying what a system is *not*.

Complementing this, the profile avatar represents [SCP-2521](https://scp-wiki.wikidot.com/scp-2521) (••|•••••|••|•)—an entity that cannot be mediated through written language, further reinforcing communication through non-linguistic structures and definition by absence.

---

## Contact

- **Email:** [fQwQf@fqwqf.xyz](mailto:fQwQf@fqwqf.xyz)
- **Telegram:** [@fQwQf6](https://t.me/fQwQf6)
