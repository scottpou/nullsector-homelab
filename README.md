# Null Sector 2.0

Single-node Proxmox VE homelab server for media, storage, and local AI inference.

## Summary

| Component | Specification |
|---|---|
| Motherboard | Supermicro H11DSi-NT, dual socket SP3 |
| CPU | 2 × AMD EPYC 7501 (64 cores / 128 threads total) |
| Memory | 512 GB DDR4-2400 ECC RDIMM (16 × 32 GB) |
| GPU | 2 × NVIDIA Tesla T4 (16 GB each) |
| System storage | 4 TB Samsung 990 PRO NVMe |
| Bulk storage | 18 TB Seagate Exos X18 |
| Network | 2 × 10GBase-T onboard, plus dedicated IPMI |
| Cooling | 3 × Phanteks T30-120 case fans, passive CPU heatsinks |
| Power supply | be quiet! Power Zone 2, 1200 W |
| Hypervisor | Proxmox VE 9 on ZFS |

## Hardware

### Motherboard

| | |
|---|---|
| Model | Supermicro H11DSi-NT, revision 1.01 |
| Form factor | E-ATX (12" × 13.05") |
| Memory slots | 16 DIMM, 8 per CPU, one per channel |
| PCIe 3.0 x16 slots | 2 (slots 2 and 4, both on CPU 1) |
| PCIe 3.0 x8 slots | 3 (slots 3 and 5 on CPU 1, slot 1 on CPU 2) |
| M.2 | 1 × M-key, 2280 or 22110, PCIe 3.0 x2 or SATA |
| Internal NVMe ports | 2 × PCIe 3.0 x4 |
| SATA | 10 × 6 Gb/s |
| Ethernet | 2 × 10GBase-T (Intel X550) |
| Management | ASPEED AST2500 BMC, IPMI 2.0, dedicated LAN port |

### Expansion slots

| Slot | Type | CPU | Installed |
|---|---|---|---|
| 1 | PCIe 3.0 x8 | 2 | NVMe adapter (Samsung 990 PRO) |
| 2 | PCIe 3.0 x16 | 1 | Tesla T4 |
| 3 | PCIe 3.0 x8 | 1 | Empty |
| 4 | PCIe 3.0 x16 | 1 | Tesla T4 |
| 5 | PCIe 3.0 x8 | 1 | Empty |

### CPU

| | Per CPU | Total |
|---|---|---|
| Model | AMD EPYC 7501 (Naples, Zen) | 2 × EPYC 7501 |
| Cores / threads | 32 / 64 | 64 / 128 |
| Base clock | 2.0 GHz | |
| Boost clock | 2.6 GHz all-core, 3.0 GHz maximum | |
| L3 cache | 64 MB | 128 MB |
| Memory channels | 8 × DDR4, up to 2666 MT/s | 16 |
| TDP | 155 W / 170 W | 310 W / 340 W |

### NUMA topology

Each CPU contains four dies with their own memory controllers, so the host presents eight NUMA nodes of 8 cores / 16 threads.

| Node | CPU threads |
|---|---|
| 0 | 0–7, 64–71 |
| 1 | 8–15, 72–79 |
| 2 | 16–23, 80–87 |
| 3 | 24–31, 88–95 |
| 4 | 32–39, 96–103 |
| 5 | 40–47, 104–111 |
| 6 | 48–55, 112–119 |
| 7 | 56–63, 120–127 |

### Memory

| | |
|---|---|
| Capacity | 512 GB |
| Configuration | 16 × 32 GB, all slots populated, one DIMM per channel |
| Module | Samsung M393A4K40BB1-CRC |
| Type | DDR4 registered ECC, dual rank (2Rx4), 1.2 V |
| Speed | 2400 MT/s |
| Per NUMA node | 64 GB, 2 channels |

### GPU

| | Per card |
|---|---|
| Model | NVIDIA Tesla T4 |
| Quantity | 2 |
| Architecture | Turing (TU104) |
| CUDA cores | 2,560 |
| Tensor cores | 320 |
| RT cores | 40 |
| Memory | 16 GB GDDR6 with ECC |
| Memory bandwidth | Up to 320 GB/s |
| Compute | 8.1 TFLOPS FP32, 65 TFLOPS FP16, 130 TOPS INT8 |
| Interface | PCIe 3.0 x16 |
| Form factor | Single-slot, low-profile, passively cooled |
| Power | 70 W, slot powered |

The two cards are separate 16 GB devices, not a single 32 GB pool. Turing does not support BF16.

Each card is passed through to one guest:

| Card | PCI address | NUMA node | Guest |
|---|---|---|---|
| 1 | 21:00.0 | 2 | 100 (jellyfin) |
| 2 | 31:00.0 | 3 | 103 (inference) |

### Cooling

| | |
|---|---|
| Case fans | 3 × Phanteks T30-120 (PH-F120T30), 120 × 30 mm, on a wall between the drive cages and the motherboard |
| Airflow | Front to back |
| Fan control | Daisy-chained to one motherboard header (`FAN1`), so the board reports one speed for all three |
| Fan profiles | Hybrid (1,200 RPM), Performance (2,000 RPM), Advanced (3,000 RPM), set by a switch on each fan |
| CPU | Passive heatsinks, cooled by the case fans |
| GPU | Passive, cooled by the case fans |

### Power supply

| | |
|---|---|
| Model | be quiet! Power Zone 2 (BP030US) |
| Capacity | 1200 W |
| Standard | ATX12V 3.1, PCIe 5.1 |
| Efficiency | 80 Plus Platinum, Cybenetics Platinum |

### Storage

| Pool | Device | Pool size | Layout | Use |
|---|---|---|---|---|
| `rpool` | Samsung 990 PRO 4 TB, NVMe, PCIe 3.0 x4 link on NUMA node 6 | 3.62 TiB | Single disk | Proxmox and guest disks |
| `bulk` | Seagate Exos X18 18 TB (ST18000NM000J), SATA 6 Gb/s, 7,200 RPM, 256 MB cache | 16.4 TiB | Single disk | Data (`bulk/data`), backups (`bulk/backups`), VM data (`bulk/vmdata`) |

## Guests

| ID | Name | vCPU | Memory | Disk | GPU | Role |
|---|---|---|---|---|---|---|
| 100 | jellyfin | 6 | 16 GB | 128 GB | Tesla T4 | Media streaming |
| 101 | media-automation | 4 | 8 GB | 64 GB | None | Media library automation |
| 102 | paperclip | 8 | 16 GB | 100 GB | None | AI agent orchestration ([Paperclip](https://paperclip.ing/)) |
| 103 | inference | 16 | 64 GB | 300 GB | Tesla T4 | Local LLM inference |
| | **Allocated** | **34** | **104 GB** | **592 GB** | | |

All guests are virtual machines with their disks on `rpool`. Guests 102 and 103 carry the `ai` tag in Proxmox.

## License

[MIT](LICENSE)
