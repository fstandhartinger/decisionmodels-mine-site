# Linux: the native mining host

Linux x86_64 with a compatible NVIDIA GPU is the default path for this release. {{HUMAN_NOTE}}

## Agent step: inspect before changing anything

Run the pinned kit's read-only check:

```bash
./reaxctl doctor --json
./reaxctl plan --mode localnet --json
```

For live Global model pots, use **Miner Kit {{MODEL_KIT_TAG}}** and the [Inference Mining v2 guide](https://reax.co/mining/v2/). The legacy Release 1.2 bridge (ended 11 December 2026 at 14:00 UTC) used four pools. For legacy s1-fast local rehearsal, one NVIDIA GPU with 24 GB or more VRAM (GPU memory), an R580+ driver for CUDA 13, 4 CPU cores, 32 GB RAM and 20 GB free disk are required. The legacy s1-pro pool used mammoth-1 (manifest 3f3558e583b0a1d6) from 30 October 2026 at 09:00 UTC; it needs an NVIDIA GPU with at least 48 GB and 100 GB of free disk (about 55 GB weights plus 30 GB image and headroom). Only the RTX PRO 6000 Blackwell Server Edition has been measured; other cards must pass the self-check. Legacy s1-lite needs an NVIDIA GPU with 8 GB or more (Jetson Orin 8 to 64 GB is not yet calibrated on real hardware), and legacy s1-cpu works on any x86-64 CPU with AVX2 or ARMv8.2 CPU with 4 or more cores and 4 GB RAM (no GPU). Kit 0.1.9 installs the legacy mammoth runtime with pinned FLA configs for local practice; upgrade older legacy kits first and require a passing mammoth self-check. Docker Engine, Compose and the NVIDIA Container Toolkit must work together. A reported CUDA version alone does not prove the pinned model runs. Other NVIDIA cards need calibration; see the [release descriptor](/releases/current.json).

## Agent step: practice first

Follow the [agent playbook](/agent.md).

## Human step: permissions and custody

Approve admin changes before Docker/toolkit installation. Keep the funded coldkey (funds key) on a separate trusted device. The miner gets only the operational hotkey (miner’s work key) and public coldkey address. See [wallet guidance](/wallets).

## Networking

A public IP and inbound TCP 8091 are required. Approve any router/firewall changes. Never expose the model’s supporting services (sidecars) on ports 8101–8104 or 8000. Carrier-grade NAT may prevent inbound connections; do not assume port forwarding fixes it. Check actual external reachability before a payment.

## AMD or no GPU

This release does not support AMD GPUs, but a machine without a supported NVIDIA GPU can still serve the s1-cpu pool (x86-64 with AVX2, or ARMv8.2, 4 or more cores); see [hardware](/hardware). {{GPU_NOTE}} A separately owned or approved remote NVIDIA Linux host is another route; the agent must never rent it itself.

[Protocol and scoring](https://reax.dev/mine/) · [Troubleshooting](/troubleshooting)

[Mining terms explained](/wallets#glossary)
