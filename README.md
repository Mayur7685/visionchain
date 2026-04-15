# VisionChain

> **Onchain AI Vision Platform — hardware + software, built on the 0G Network.**
> Edge AI for India's 63M+ MSMEs **plus** a verifiable vision data layer for the global CV community. One stack: 0G Chain + 0G Storage + 0G Compute.

🏆 Submission for the **0G APAC Hackathon 2026**
📍 Track: Agentic Infrastructure & AI-Native Applications
🔗 0G integration: **all three planes — Chain (EVM) + Storage + Compute**

---

## 1. The pitch

VisionChain is two products on one stack:

**🏭 Hardware product — VisionChain Edge** (MSME-focused)
On-prem AI vision device that runs YOLOv8 + Phi-3 locally, offloads heavy jobs to 0G Compute, stores models/data on 0G Storage, and **pays MSMEs in tokens for the training data they contribute**. Targets India's 63M MSMEs in textile, auto, retail, agri.

**💻 Software product — VisionChain Studio** (developer-focused)
A verifiable vision data layer for computer vision developers — datasets with cryptographic provenance, an open dataset marketplace where contributors get paid via royalties, fine-tuning pipelines, and pay-per-use billing — all settled by smart contracts on 0G Chain. **This is a category that doesn't exist today**: vision datasets and models with onchain ownership, transparent royalties, and verifiable lineage.

The two products feed each other: the hardware generates real-world labeled datasets that flow into the software marketplace; the software's fine-tuned models flow back to edge devices via OTA.

---

## 2. Why 0G enables a new category (not a clone of anything)

Traditional vision-AI platforms force a tradeoff: either centralize everything (lose ownership, leak IP, single point of failure) or self-host (lose collaboration and discoverability). 0G's three planes break the tradeoff:

| Capability | Why it's only possible on 0G |
|---|---|
| **Cryptographic dataset provenance** | Merkle root of every dataset version is anchored on 0G Chain. Any party can prove which dataset trained which model. |
| **Open dataset marketplace with onchain royalties** | Datasets are ERC-721 assets with EIP-2981 royalties; every download routes payment to the original publisher and contributing annotators automatically. |
| **MSME data → token rewards** | 0G Chain settlement makes micropayments to data contributors economically viable. Cloud platforms can't do this. |
| **Hyperstructure guarantee** | If our team disappears, datasets stay retrievable on 0G Storage and contracts keep paying — passes the hyperstructure test from `concepts/SKILL.md`. |
| **Pay-per-use compute, not subscriptions** | 0G Compute escrow charges per fine-tune job. No monthly seat fees. |

**Network targets** (verified against `0gskills.com/ship`):
- Mainnet: **Aristotle**, Chain ID `16661`, RPC `https://evmrpc.0g.ai`
- Testnet: **Galileo**, Chain ID `16602`, RPC `https://evmrpc-testnet.0g.ai`
- Compiler target: `cancun` (mandatory)
- SDKs: `@0gfoundation/0g-ts-sdk` (TS) / `github.com/0gfoundation/0g-storage-client` (Go)

---

## 3. Honest 0G-feature feasibility (we will not lie to judges)

Most "onchain X" pitches overclaim. Here's what's actually buildable on 0G *today* vs what needs workarounds vs what we'd build from scratch:

| Feature | 0G primitive | Feasibility | Our approach |
|---|---|---|---|
| **Dataset storage** (images + COCO/YOLO annotations) | 0G Storage SDK | ✅ **Buildable now** | Ship in v1 |
| **Dataset versioning + provenance** | 0G Storage + Chain (Merkle roots onchain) | ✅ **Strong fit** — uniquely possible on 0G | Ship in v1 — core differentiator |
| **Pay-per-use billing** | 0G Chain + escrow contracts | ✅ **Native** | Ship in v1 |
| **Open dataset marketplace** | 0G Storage + Chain | ✅ **Strong fit** | Ship in v1 |
| **Fine-tuning** (custom models on user data) | 0G Compute (fine-tuning is live) | ✅ **Buildable now** | Ship in v1 |
| **Model training from scratch** | 0G Compute (training "coming soon") | ⚠️ **Partial** | Punt to v2; fine-tune-only in v1 |
| **Vision model inference** (deploy YOLO via API) | 0G Compute Inference (LLMs only today) | ⚠️ **Workaround** | Edge-device inference covers it; cloud inference deferred until 0G expands |
| **Annotation tooling** (bounding boxes, segmentation UI) | No 0G primitive | 🔴 **Hard** — months of canvas UI | Integrate **Label Studio** open source, don't reinvent |

**Honest takeaway:** What we can ship in 3–4 months that genuinely doesn't exist anywhere is **a verifiable vision data layer + open dataset marketplace + onchain fine-tuning**. That's our software v1.

---

## 4. Architecture

### Three-plane mapping (per 0G's own design model)

<img width="1840" height="1500" alt="visionchain_architecture" src="https://github.com/user-attachments/assets/ff4ba628-62c4-4309-86f6-e637e4157622" />

### Smart contracts (6)

| Contract | Standard | Purpose |
|---|---|---|
| `DeviceRegistry.sol` | ERC-5192 (soulbound) | Edge device identity bound to SE050 pubkey |
| `DataRewardPool.sol` | EIP-712 | Pays MSMEs for training-data contributions |
| `DatasetRegistry.sol` | ERC-721 + EIP-2981 | Dataset listings with Merkle root, royalties to publisher + annotators |
| `ModelMarketplace.sol` | ERC-721 + EIP-2981 | Model listings with 0G Storage root hash |
| `ComputeEscrow.sol` | Custom | Holds funds for 0G Compute jobs, releases on verified result |
| `SubscriptionManager.sol` | ERC-20 `permit` | Edge DaaS billing + Studio Pro tier |

---

## 5. Two product flows

### Flow A — Hardware: MSME data reward
```
1. Edge device captures factory video
2. Privacy pipeline blurs faces/plates ON-DEVICE
3. Anonymized batch → 0G Storage → root hash returned
4. Device calls DataRewardPool.submitContribution(deviceId, rootHash, sig)
5. Oracle fine-tunes candidate model on 0G Compute
6. Accuracy delta vs validation set → tier (Gold/Silver/Bronze)
7. Oracle submits signed result → DataRewardPool pays USDC to MSME
8. Improved model → 0G Storage → ModelMarketplace.list(rootHash)
9. All opted-in devices pull updated model via OTA → flywheel
```

### Flow B — Software: Studio dataset → fine-tune → publish
```
1. CV developer uploads images to Studio
2. Annotates in embedded Label Studio (open source, self-hosted)
3. Studio packages dataset (COCO/YOLO format) → uploads to 0G Storage
4. DatasetRegistry.publish(rootHash, metadata, price) — minted as ERC-721
5. Developer triggers fine-tune: Studio calls ComputeEscrow.deposit() →
   dispatches LoRA job to 0G Compute (live today)
6. Fine-tuned model artifact → 0G Storage → ModelMarketplace.list(rootHash)
7. Other developers can buy dataset OR model license; royalties auto-routed
8. Cross-pollination: Edge devices (Flow A) consume models from Flow B
```

---

## 6. Current status (checkpoint)

### ✅ Done
- Blueprint v2.0 finalized — hardware + software scope locked
- Full technical plan in [`plan.md`](plan.md), grounded in 0Gskills modules
- Honest 0G-feature audit complete (see §3) — we know exactly what we can and can't ship
- Network config locked (Galileo + Aristotle chain IDs, RPCs, explorers)
- Hardware BOM finalized (Edge Basic ~₹18k, Edge Pro ~₹38k)
- Repo skeleton with Foundry scaffold (`evm_version = "cancun"`)

### 🛠 In progress
- [ ] `DeviceRegistry.sol` + `DatasetRegistry.sol` — unit tests on Galileo
- [ ] Studio dataset uploader using `@0gfoundation/0g-ts-sdk` (forked from official starter kit)
- [ ] Label Studio integration spike (self-hosted, embedded in Studio)
- [ ] Edge device prototype #1 — Ubuntu 22.04 image with `og-sync-daemon`
- [ ] Studio frontend skeleton (React, dataset list + upload + fine-tune dashboard)

### 🎯 Next 30 days (toward final submission)
1. Deploy all 6 contracts on **Galileo testnet** (Chain ID `16602`)
2. **Software demo:** upload a 100-image dataset → annotate in Label Studio → publish on `DatasetRegistry` → fine-tune YOLOv8 LoRA via 0G Compute → list resulting model on `ModelMarketplace` — all txs visible on `chainscan-galileo.0g.ai`
3. **Hardware demo:** YOLOv8 defect detection on RPi 5 → upload anonymized batch to 0G Storage → reward tx on Galileo
4. Single-job 0G Compute call (Llama-3-8B inference) settled via `ComputeEscrow`
5. Studio live web demo (Vercel) hitting Galileo
6. 1 pilot MSME conversation in Surat textile cluster + 5 CV developer interviews for Studio

### 🔭 Beyond hackathon
Audit → Aristotle mainnet (Months 4–6) → 100 edge devices + 500 Studio users (Months 7–12) → vision inference on 0G Compute when it ships → Series A (Year 2).

---

## 7. Repo layout

```
visionchain/
├── contracts/                        # Foundry, evm_version="cancun"
│   ├── src/
│   │   ├── DeviceRegistry.sol        # Edge device identity (ERC-5192)
│   │   ├── DataRewardPool.sol        # MSME data → token rewards
│   │   ├── DatasetRegistry.sol       # Studio dataset listings (ERC-721)
│   │   ├── ModelMarketplace.sol      # Model listings + royalties
│   │   ├── SubscriptionManager.sol   # DaaS + Studio Pro billing
│   │   └── ComputeEscrow.sol         # 0G Compute job escrow
│   ├── test/                         # unit + invariant + fork tests
│   └── script/Deploy.s.sol           # CREATE2 deterministic deploy
├── studio/                           # 💻 Software product (web app)
│   ├── frontend/                     # React + Tailwind + ethers v6
│   ├── api/                          # FastAPI backend
│   ├── labelstudio-integration/      # Embedded annotation
│   └── compute-dispatch/             # 0G Compute job orchestration
├── device-firmware/                  # 🏭 Hardware product
│   ├── og-sync-daemon/               # Python: signs txs via SE050
│   ├── og-storage-client-wrapper/    # Go binary on 0g-storage-client
│   ├── inference/                    # YOLOv8, llama.cpp, PaddleOCR
│   └── privacy/                      # OpenCV blur pipeline
├── oracle/                           # Data reward validation service
├── infra/
│   ├── chain.config.ts               # Galileo + Aristotle constants
│   └── multisig/                     # Safe deploy + admin scripts
└── docs/
    ├── plan.md                       # Full technical plan
    ├── feasibility-audit.md          # Honest 0G feature mapping
    ├── threat-model.md
    └── runbooks/
```

---

## 8. Tech stack

| Layer | Tech |
|---|---|
| Onchain | Solidity (`cancun`), Foundry, OpenZeppelin v5, EIP-712, ERC-5192, ERC-721, EIP-2981 |
| 0G Storage | `@0gfoundation/0g-ts-sdk`, `0g-storage-client` (Go), Turbo indexer |
| 0G Compute | Fine-tuning (live), LLM inference (live) per `docs.0g.ai/developer-hub/building-on-0g/compute-network` |
| Studio frontend | React, Tailwind, ethers v6, RainbowKit, Label Studio (open source, embedded) |
| Studio backend | FastAPI, PostgreSQL (off-chain index), Celery for job queues |
| Edge AI | YOLOv8 (Hailo-8L / Jetson), Phi-3 Mini + Gemma 2B (llama.cpp INT4), PaddleOCR |
| Edge OS | Ubuntu 22.04, Docker, ONNX Runtime, FastAPI, MQTT |
| Privacy | OpenCV blur, Flower (federated learning, Phase 2) |
| Identity | NXP SE050 secure element → EVM keypair |
| Indexing | Subgraph or 0G-native indexer + Grafana |

---

## 9. Why this wins on judging criteria

| Criterion | VisionChain answer |
|---|---|
| **0G integration depth** | Uses **all three** 0G primitives (Chain, Storage, Compute) across **two products** that share infrastructure |
| **Honest scoping** | We publish a feature-by-feature feasibility audit (§3) — judges see we know what's real and what isn't on 0G today |
| **New category, not a port** | Onchain dataset provenance + royalties + MSME data rewards = primitives that simply do not exist in any web2 product |
| **Two markets, one stack** | India MSME hardware (₹1.94 Cr Y1 → ₹6.45 Cr Y2) + global CV developer software |
| **Hyperstructure test** | If the team disappears, datasets stay retrievable on 0G Storage, contracts keep paying — passes the test from `concepts/SKILL.md` |
| **Documentation** | Full plan in `/docs/plan.md`, feasibility audit in `/docs/feasibility-audit.md`, threat model, runbooks |

---

## 10. Built with 0Gskills

Architecture and code follow the [0Gskills](https://0gskills.com) modular skill index:

| Workstream | 0Gskills modules |
|---|---|
| Smart contracts | `ship`, `standards`, `tools`, `security`, `testing`, `audit` |
| Storage + compute integration | `concepts`, `orchestration`, `money-legos` |
| Studio + Edge frontend | `frontend-ux`, `frontend-playbook`, `wallets` |
| Ops | `indexing`, `qa`, `gas`, `protocol`, `contract-addresses` |

---

*Submitted to the 0G APAC Hackathon 2026. One stack, two products: edge hardware for India's MSMEs + a verifiable vision data layer for the world.*
