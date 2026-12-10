# Hardware: which machines can mine

For the live model pots, use **Miner Kit {{MODEL_KIT_TAG}}** and the [Inference Mining v2 guide](https://reax.co/mining/v2/). The [model-pot kit manifest](/releases/model-pots-kit.json) has the pinned installer, archive checksum and exact release descriptor. The bundled local rehearsal below uses the legacy pool kit.

{{HUMAN_NOTE}}

Kit 0.1.9 includes the active mammoth-1 s1-pro runtime and pinned FLA configs. Upgrade older kits before installing s1-pro; run the mammoth self-check and require PASS before serving.

[Mammoth runtime and self-check guide](https://github.com/reaxlabs/reax-subnet/blob/v1.2.0-rc11.post8.1-kit1/docs/MINER.md#s1-pro-switches-from-rune-to-mammoth-1-on-fri-30-oct-2026-0900-utc-release-120rc11post81)


A REAX miner serves one pinned model exactly as the validators run it. Validators compare answers with their own reference run, so the machine has to run the **exact pinned weights in the pinned runtime image**. The current validator pool rules have four pools, from a 48 GB datacenter GPU down to a plain CPU. The table below shows those active rules; its s1-pro row uses mammoth-1 (manifest 3f3558e583b0a1d6), effective since 30 October 2026 at 09:00 UTC. Each model serves one pool, and a single-model hotkey commits to it as `reax-s1/1:<pool>:<manifest_id>`; the miner CLI does this for you. Since block 9331987 (about 13:00 UTC on 21 October 2026) one hotkey can carry several models plus one competition entry, see [below](#several-models-and-a-competition-entry-on-one-hotkey-from-block-9331987).

## Current validator pool rules

| Pool | Model | Hardware | Share of the inference part |
|---|---|---|---|
| `s1-fast` | Plumb-4B, bf16 weights ≈ 9 GB | NVIDIA GPU, **≥ 24 GB** VRAM, driver R580+ (CUDA 13) | GPU tier 80 %, 35 % of it |
| s1-pro | mammoth-1, about 54.7 GB, MIT | NVIDIA GPU, 48 GB or more VRAM; only RTX PRO 6000 Blackwell Server Edition measured | GPU tier 80 %, 65 % of it |
| `s1-lite` | Plumb-4B, 8-bit GGUF (4.48 GB), llama.cpp | NVIDIA GPU with **≥ 8 GB**, including Jetson Orin (8 GB or more) | small-GPU tier 15 % |
| `s1-cpu` | Gutsy 0.8B, 8-bit GGUF (0.81 GB), llama.cpp | any x86-64 CPU with AVX2 or an ARMv8.2 CPU, 4+ cores, 4 GB RAM | CPU tier 5 % |

Shares apply to the inference part of miner emissions (30 % from Monday 2 November 2026, 14:30 UTC, 40 % before then, and follows measured customer demand; see [rewards](/rewards-and-risks#how-miner-rewards-are-split)). Two rules shape them:

- **Tier order:** the average per miner in a tier is at most half of the tier above.
- **Empty pools:** a pool without an eligible miner passes its share pro rata to the other inference pools. Only when no pool has an eligible miner does the inference part go to the subnet owner's UID (burned). Unpaid competition parts go to miners instead: 70 % to the generalist track and 30 % to inference, pro rata to existing earnings in the same weight set. A tiny technical remainder can still be burned (see [rewards](/rewards-and-risks)).

Tiers, shares and targets change with a release. Changes take effect when we publish them, without advance notice, unless we give a later effective time. See the [emission rules](https://reax.co/competitions/faq/#faq-inference-add-model).

Common to the GPU pools: Linux x86_64 (WSL2 conditional), 4 CPU cores, 32 GB RAM, Docker + NVIDIA container toolkit, public IP with inbound TCP 8091, synchronised clock. Free disk per pool: `s1-fast` 20 GB, `s1-pro` 100 GB, `s1-lite` 8 GB, `s1-cpu` 3 GB.

Is the fast model easy to run at home? **Yes, if you have a 24 GB NVIDIA card** such as an RTX 3090, 4090 or 5090. With a smaller NVIDIA card (8 GB or more) or no GPU, use `s1-lite` or `s1-cpu`. Apple, AMD and Intel GPUs are not used; the GPU runtimes are pinned CUDA builds.

Release 1.2.0rc11.post8.1-kit1 uses these single-backend miner defaults so capacity probes can measure the full speed:

| Pool | `REAX_PER_CALLER_CONCURRENCY` | `REAX_PER_CALLER_PER_MINUTE` | `REAX_MAX_CONCURRENT` | `REAX_MAX_PENDING_PER_IP` |
|---|---|---|---|---|
| `s1-pro` | 64 | 728 | 16 | 128 |
| `s1-fast` | 64 | 888 | 16 | 128 |
| `s1-lite`, `s1-cpu` | 32 | 456 | 8 | 64 |

`reaxctl install` inherits these defaults from the pinned miner image. Update the images and remove older, lower overrides in your existing `miner.env` or Compose environment. For several models, leave the overrides unset: the first three limits apply per model, while pending per IP is shared and follows the largest caller concurrency. Several backends can raise the defaults automatically.

The per-hotkey caps are **640 decisions/s for s1-pro** and **2560 decisions/s for s1-fast**, both **from Tue 27 Oct 2026 16:00 UTC**, when REAX validators switch. The s1-lite and s1-cpu caps stay unchanged.

## s1-pro: mammoth-1 (48 GB or more)

| Item | Current requirement |
|---|---|
| Model | baselabs/mammoth-1, pinned revision 61cec44c281c693992e3d6ebeb44dd3402dfa186 |
| Manifest | 3f3558e583b0a1d6 |
| Weights and licence | About 54.7 GB; MIT |
| Minimum GPU | One NVIDIA GPU with at least 48 GB VRAM |
| Measured card | RTX PRO 6000 Blackwell Server Edition only |

The minimum VRAM is the pool requirement, not a claim that every 48 GB card has been measured. Run reax-selfcheck --model s1-pro on other cards and require **PASS** before committing. The exact pinned weights and runtime are required; other model revisions and quantisations do not count.

- **Kit command:** ./reaxctl install --mode mainnet --pool s1-pro --yes --json --confirm-mainnet, then run reax-selfcheck --model s1-pro. It must print PASS before you commit.
- Each round asks 8 decisions and verifies 3. Capacity target: 10 decisions per second.
## s1-lite: small GPU, including Jetson Orin

- **Model:** the s1-fast model Plumb-4B v5 as `GGUF Q8_0` (4.48 GB, pinned file) on llama.cpp CUDA (`runtimes/s1-gguf`). Same prompt and temperature as s1-fast.
- **Hardware:** NVIDIA GPU with 8 GB or more. A Jetson Orin (JetPack 6) with 8 GB or more unified memory uses the arm64 Jetson image. The Orin Nano 4 GB is too small. Small-GPU and Jetson hardware is **not yet calibrated on real hardware**.
- **One file per pool:** a Q4 file does not pass (mean logit distance 0.60 against 0.11 for Q8); use the pinned Q8_0 file.
- **Scoring:** 4 items per round, all verified; latency full at 1 s, zero at 12 s. Capacity target 8 decisions per second. A desktop GPU fills it; an Orin reaches a fraction. Measured in the sidecar: RTX 5070 Ti 33 decisions/s, RTX A6000 24/s.
- **Kit command:** `./reaxctl install --mode mainnet --pool s1-lite --yes --json --confirm-mainnet`

## s1-cpu: no GPU needed

- **Model:** Gutsy 0.8B v0.4 (Apache-2.0) as `GGUF Q8_0` (812 MB) on llama.cpp CPU.
- **Hardware:** any x86-64 CPU with AVX2 or an ARMv8.2 CPU, 4+ cores, 4 GB RAM.
- **Speed:** about 1 s per decision on 4 cores, 0.7–1.0 s on 8 cores.
- **Scoring:** 4 items per round, all verified; latency full at 2 s, zero at 30 s. Capacity target 1 decision per second. Answers on x86 and ARM match within a small margin (mean logit distance 0.035 on ARM, emulated).
- **Kit command:** `./reaxctl install --mode mainnet --pool s1-cpu --yes --json --confirm-mainnet`

## Measured cards (s1-fast)

Decisions per second on the validator's reference path, one decision at a time (from the subnet's calibration, October 2026). A round asks for 8 decisions and gives full speed credit at 0.5 s, so every card below is fast enough; latency between you and the validators matters more than a faster GPU.

| Card | VRAM | Decisions/s | Verdict |
|---|---|---|---|
| RTX 3090 | 24 GB | ≈ 27 | eligible |
| RTX 4090 | 24 GB | ≈ 30 | eligible |
| RTX 5090 | 32 GB | ≈ 42 | eligible |
| RTX A6000 | 48 GB | ≈ 19 | eligible |
| L40S | 48 GB | ≈ 31 | eligible |
| RTX PRO 6000 Blackwell | 96 GB | ≈ 56 | eligible |
| H100 80GB | 80 GB | ≈ 61 | eligible |
| A100, H200, B200, B300, A10/L4 (24 GB) | ≥ 24 GB | not yet measured | should work; run the kit's calibration self-check before serving |
| RTX 4080/5080, 4070 Ti Super, laptop GPUs (incl. laptop "RTX 4090", 16 GB) | 16 GB | — | not enough memory for s1-fast; can serve `s1-lite` |
| AMD, Intel, no GPU | — | — | no GPU pool; an x86-64 or aarch64 Linux CPU can serve `s1-cpu` (aarch64: ARMv8.2+; not tested on macOS); can also act as the controller for a remote NVIDIA server |
| Apple Silicon (macOS) | — | — | no local mining on macOS; use it as the controller for a remote NVIDIA Linux server |

Two machines with the same card can still give slightly different results, so the kit runs a self-check on your machine before you start serving.

## One file per pool, no other precision

Each pool has exactly one pinned build. `s1-fast` and `s1-pro` require the bf16 weights in the pinned runtime; `s1-lite` and `s1-cpu` require the pinned 8-bit GGUF file. A different quantisation (FP8, NVFP4, INT4, Q4) or an online-quantised build answers differently, and the validators score it badly or strike it. Nothing in this release needs Blackwell-only formats.

## Several GPUs, big nodes

One hotkey (UID) serves one pool, or several pools since block 9331987 (see below), and has its own registration and public port. Inside a pool, weight = score × **verified capacity**, capped at the pool's target. Capacity is measured by surprise load probes (about one round in ten, at a time you cannot predict) that hit **all UIDs of a pool at the same moment**. So many hotkeys on one machine share that machine's throughput and add nothing, while one hotkey with more GPUs behind it counts more, up to the target. A UID that was never measured has capacity 0 until its first probe, which comes in the next round it answers. A bad answer is a strike and resets the moving average and the capacity. Give each miner its own GPU (do not share a GPU with other work) and its own public port.

### Several machines in different places behind one hotkey (opt-in)

Since subnet release 1.2.0rc9.post5, machines that are not in one private network can serve one hotkey (`s1-fast` and `s1-pro` only, off by default, `REAX_FEATURE_MULTINODE=1`). One small, stable **gateway** server runs the miner and is the only machine that holds the hotkey; it needs no GPU and should be close to the workers (within about 20–30 ms). Every **worker** runs the pinned runtime exactly as a single-machine miner does, plus `reax-runtime-relay`, which forwards signed requests from the gateway; workers never see the hotkey. Run the self-check on every worker before you add it, and firewall the relay port so only the gateway reaches it. Step-by-step guide: [docs/MINER.md, "Several machines in different places behind one hotkey"](https://github.com/reaxlabs/reax-subnet/blob/main/docs/MINER.md#several-machines-in-different-places-behind-one-hotkey-multinode-opt-in) · design and threat analysis: [docs/DESIGN-MULTINODE.md](https://github.com/reaxlabs/reax-subnet/blob/main/docs/DESIGN-MULTINODE.md). The bundled kit adds this when it moves to that release.

## Several models and a competition entry on one hotkey (from block 9331987)

Since chain block **9331987** (about **13:00 UTC on 21 October 2026**, release 1.2.0rc10) one hotkey can

- serve **several pools** behind one public port (`REAX_MODELS`, for example `s1-lite,s1-cpu`), and
- hold **one competition entry** (generalist track or engine track) next to its inference commitment.

Validators read both since that block. Before it, the miner refused to start with two or more models and `reax-commit` refused to write a second element.

What it does and does not change:

- Every model is scored as its own slot with its own pool cap, its own score and its own strikes, exactly like a separate hotkey. You save registrations, not hardware: each model still needs its own runtime on your machine, its own weights and its own free disk, and the pool hardware above applies per model.
- Each model has its own runtime (ports 8101 s1-fast, 8102 s1-pro, 8103 s1-lite, 8104 s1-cpu; loopback only, never published) and its own limits. The miner publishes one commitment, `reax-s1m/1:<pool>:<manifest_id>,<pool>:<manifest_id>`.
- `reaxctl install` still installs one pool. For several models use the example compose file in the bundled kit (kit 0.1.9, `service/docker-compose.multimodel.example.yml`) and follow [docs/MULTIMODEL.md](https://github.com/reaxlabs/reax-miner-kit/blob/main/docs/MULTIMODEL.md). In short: one runtime per model with the same token file, `REAX_MODELS=<pool>,<pool>` and `REAX_<POOL>_RUNTIME_URL=http://127.0.0.1:<port>` on the miner.
- Write the competition entry with the tools in the miner image, never with a hand-made `btcli` commit, because every commitment write replaces all fields and would delete your inference commitment. With the miner's compose file (`C="docker compose -f <compose file> run --rm --no-deps"`):

```bash
$C --entrypoint reax-commit miner show                        # fields on chain and how validators read them
$C --entrypoint reax-commit miner set "reax-spec/1:<track_id>:<owner>/<repo>@<40-hex revision>" --dry-run
$C --entrypoint reax-commit miner set "reax-spec/1:<track_id>:<owner>/<repo>@<40-hex revision>"
$C --entrypoint reax-commit miner withdraw competition        # removes only the competition entry
```

  Run `--dry-run` first and read the fields it would write: the first one must be your inference commitment. The competition entry is evaluated on the subnet's own worker, never on your serving GPU. Track ids, deadlines and rules are on [reax.co/competitions](https://reax.co/competitions). Engine entries use `reax-engine-submit <image>@sha256:<digest>` in the same way; the REAX Engine track opened on 20 October 2026, 18:00 UTC and is now paused after its Friday 30 October slot, with no next crowning scheduled.
- The subnet documentation is the source of truth: [docs/MINER.md, "Several models on one hotkey"](https://github.com/reaxlabs/reax-subnet/blob/main/docs/MINER.md#several-models-on-one-hotkey-and-a-competition-entry-next-to-it) and [docs/DESIGN-MULTIROLE.md](https://github.com/reaxlabs/reax-subnet/blob/main/docs/DESIGN-MULTIROLE.md).

## Network

The miner needs a public IPv4 or IPv6 address with one inbound TCP port (default 8091). At home that means a port forward on your router. If a provider maps another external port, set `REAX_EXTERNAL_PORT` to it. Many rented "container pods" cannot run Docker or expose a fixed port; choose a VM or bare-metal server. See [rent a GPU](/rent).

## How your agent checks this

```bash
./reaxctl doctor --json
```

It reports the GPU, VRAM, driver, Docker, NVIDIA toolkit, disk, RAM, clock and ports, lists `eligible_pools` and gives a `fix` for every blocker. [Agent playbook](/agent.md) · [Rent a GPU](/rent) · [Troubleshooting](/troubleshooting)
