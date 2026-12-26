# Null Sector 2.0

Single-node Proxmox VE homelab server for media, storage, and local AI inference.

Version 2.0 supersedes the original Dell PowerEdge R630 build, which is archived in [docs/v1-r630.md](docs/v1-r630.md).

## Hardware

| Component | Specification |
|---|---|
| CPU | 2 × AMD EPYC 7501 (64 cores / 128 threads total) |
| GPU | 2 × NVIDIA Tesla T4 (16 GB GDDR6 each) |
| Storage | ZFS |

## Platform

- Proxmox VE 9, single node
- Each workload runs in its own virtual machine
- Guest disks are stored on ZFS

## Guests

| ID | Name | vCPU | Role |
|---|---|---|---|
| 100 | jellyfin | 6 | Media streaming |
| 101 | media-automation | 4 | Media library automation |
| 102 | paperclip | 8 | AI agent orchestration ([Paperclip](https://paperclip.ing/)) |
| 103 | inference | 16 | Local LLM inference |

Guests 102 and 103 carry the `ai` tag in Proxmox.

## Design notes

**GPU memory is 2 × 16 GB, not 32 GB.** A model that does not fit on one card has to be split across both. Splitting by layer adds capacity but not speed, because the cards work in turn.

**The T4 has no BF16 support.** It is a Turing card, so use FP16 weights or quantized GGUF builds.

**NUMA placement matters.** Each EPYC 7501 is built from four dies, each with its own memory controllers and PCIe lanes, so a dual-socket host normally presents eight NUMA nodes. A guest that uses a GPU should be pinned to the node that owns the card.

**PCI passthrough locks guest memory.** A guest with a passed-through device holds its full RAM allocation on the host, whether or not it is using it.

## Changes from v1

| | v1 | 2.0 |
|---|---|---|
| Host | Dell PowerEdge R630 | Dual-socket EPYC |
| CPU | 2 × Xeon E5-2697 v4 (36 cores / 72 threads) | 2 × EPYC 7501 (64 cores / 128 threads) |
| GPU | 2 × Tesla T4 | 2 × Tesla T4 |
| Storage | Single 4 TB NVMe | ZFS |
| Proxmox | Optional | Base platform |
| Scope | AI and containers | Media, storage, and AI |

## License

[MIT](LICENSE)
