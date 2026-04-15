# VisionChain — Build Plan on the 0G Stack

> **Two products, one stack.**
> 🏭 **VisionChain Edge** — onchain AI vision hardware for India's MSMEs.
> 💻 **VisionChain Studio** — verifiable vision data layer for CV developers (datasets + fine-tuning + marketplace).
>
> Every workstream is grounded in the **0Gskills** modules (`https://0gskills.com/<topic>/SKILL.md`) and the official **0G docs** (`https://docs.0g.ai/`). Chain IDs, RPCs, SDK names and EVM target are taken verbatim from those sources — do not substitute from memory.

---

## 0. Authoritative 0G facts used in this plan

Pulled from `0gskills.com/ship` and `0gskills.com/tools`:

| Item | Value | Source |
|---|---|---|
| Mainnet name | **Aristotle** | ship |
| Mainnet Chain ID | **16661** | ship |
| Mainnet RPC | `https://evmrpc.0g.ai` | ship |
| Mainnet explorer | `https://chainscan.0g.ai` | ship/tools |
| Testnet name | **Galileo** | ship |
| Testnet Chain ID | **16602** | ship |
| Testnet RPC | `https://evmrpc-testnet.0g.ai` | ship |
| Testnet explorer | `https://chainscan-galileo.0g.ai` | ship |
| Storage explorer (testnet) | `https://storagescan-galileo.0g.ai` | tools |
| Faucet | `https://faucet.0g.ai` | ship |
| EVM target version | **`cancun`** (Foundry/Hardhat/Remix must target this) | ship/tools |
| Storage TS SDK | `@0gfoundation/0g-ts-sdk` (peer: `ethers`) | ship/tools |
| Storage Go SDK | `github.com/0gfoundation/0g-storage-client` | ship/tools |
| Storage starter kits | `0g-storage-ts-starter-kit`, `0g-storage-go-starter-kit` | tools |
| Storage indexer (testnet turbo) | `https://indexer-storage-testnet-turbo.0g.ai` | tools |
| Compute docs | `docs.0g.ai/developer-hub/building-on-0g/compute-network/{inference,fine-tuning}` | tools |
| Verification API (testnet) | `https://chainscan-galileo.0g.ai/open/api` | tools |
| Verification API (mainnet) | `https://chainscan.0g.ai/open/api` | tools |
| Recommended prod RPCs | QuickNode, Ankr, dRPC, Thirdweb | tools |

**Rule:** before any mainnet action, re-verify these against `https://docs.0g.ai/` — system contract addresses in particular change on testnet (`contract-addresses` skill).

---

## 1. Product scope — two products, shared infrastructure

### 1.1 VisionChain Edge (hardware)
On-prem device at MSME sites running YOLOv8 + Phi-3 locally. Offloads heavy jobs to 0G Compute, stores models/data on 0G Storage, settles via 0G Chain. Pays MSMEs in tokens for training-data contributions.

### 1.2 VisionChain Studio (software)
Web app for CV developers. Upload datasets → annotate (Label Studio embed) → publish to onchain dataset marketplace with Merkle-rooted provenance and EIP-2981 royalties → fine-tune on 0G Compute → publish resulting model to onchain model marketplace.

### 1.3 Why both, why now
Edge generates real-world labeled data that flows into the Studio marketplace. Studio's fine-tuned models flow back to Edge devices via OTA. Same six contracts, same SDKs, same storage layer, same compute backend — the marginal cost of the second product is small once the first is built.

### 1.4 Honest 0G feasibility (informs scope cuts)

| Studio feature | 0G fit | v1 decision |
|---|---|---|
| Dataset storage | ✅ Buildable now | Ship |
| Dataset versioning + provenance | ✅ Strong fit (Merkle roots onchain) | Ship — core differentiator |
| Pay-per-use billing | ✅ Native (escrow contracts) | Ship |
| Open dataset marketplace + royalties | ✅ Strong fit | Ship |
| Fine-tuning | ✅ Live on 0G Compute | Ship |
| Training from scratch | ⚠️ "Coming soon" on 0G Compute | Defer to v2 |
| Vision model inference (cloud API) | ⚠️ 0G Compute Inference is LLMs only today | Defer; edge inference covers it |
| Annotation canvas UI | 🔴 No 0G primitive, months of frontend | Embed Label Studio (open source) |

---

## 2. The 0G "three planes" mapping

Per `concepts/SKILL.md`, design = placing each feature on the correct plane.

### Plane A — Execution (0G Chain EVM)
Six Solidity contracts, deployed Foundry-style with `--evm-version cancun`:

| Contract | Used by | Responsibility |
|---|---|---|
| `DeviceRegistry.sol` | Edge | Mints soulbound device identity (ERC-5192) bound to SE050 pubkey; tracks firmware hash |
| `DataRewardPool.sol` | Edge | Receives signed contribution proofs (EIP-712), pays USDC/0G to MSME wallet |
| `DatasetRegistry.sol` | **Studio** | ERC-721 listings keyed by 0G Storage Merkle root; EIP-2981 royalties to publisher + annotators |
| `ModelMarketplace.sol` | Edge + Studio | ERC-721 model licenses keyed by 0G Storage root hash; EIP-2981 royalties to model creators |
| `ComputeEscrow.sol` | Edge + Studio | Wraps 0G Compute job lifecycle: deposit → dispatch → release on verified result → refund on timeout |
| `SubscriptionManager.sol` | Edge + Studio | DaaS tiers (Edge) + Studio Pro tier; ERC-20 `permit` pull-payments |

### Plane B — Storage (0G Storage)
Per `concepts`: large blobs go here, with **indexer-coordinated uploads/downloads and Merkle proofs**. The smart contract stores only the **root hash**; the binary lives on 0G Storage.

| Asset | Origin | On Storage | Onchain footprint |
|---|---|---|---|
| Model weights (YOLOv8, Phi-3, fine-tunes) | Both | Root hash + manifest JSON | `ModelMarketplace.list(rootHash, …)` |
| OTA firmware bundles | Edge | Root hash | `DeviceRegistry.setApprovedFirmware(rootHash)` |
| Anonymized MSME training data | Edge | Root hash per batch | `DataRewardPool.submitContribution(deviceId, rootHash, sig)` |
| **Studio datasets** (images + COCO/YOLO annotations) | **Studio** | Root hash + dataset manifest | `DatasetRegistry.publish(rootHash, metadataURI, price)` |
| **Studio dataset versions** | **Studio** | New root hash per version | `DatasetRegistry.addVersion(datasetId, rootHash)` |
| Per-device configs, telemetry | Edge | Root hash, periodically updated | Optional event log only |

### Plane C — Compute (0G Compute Network)
Per `tools` and the official inference/fine-tuning docs, these are **offchain workers with onchain hooks**.

| Workload | Driven by | 0G status |
|---|---|---|
| LLM inference (≥7B params) — doc Q&A, complex reasoning | Edge + Studio | ✅ Live |
| LoRA / QLoRA fine-tuning of YOLOv8 vertical heads | Edge oracle + **Studio user jobs** | ✅ Live |
| Validation oracle accuracy-delta runs | Edge | ✅ Live (uses fine-tuning API) |
| Vision inference via cloud API | — | ⚠️ Not yet — v2 when 0G expands |
| Training from scratch | — | ⚠️ "Coming soon" — v2 |

`ComputeEscrow.sol` is the onchain hook holding funds until the job's signed result is delivered.

---

## 3. Goals and success criteria

### 3.1 Product goals
- **Edge:** replace every centralized backend in the MSME blueprint with 0G primitives. Pay MSMEs for training data via onchain settlement.
- **Studio:** ship a verifiable vision data layer where datasets and models are first-class onchain assets with provenance and royalties.

### 3.2 v1.0 ship scope
**Edge:** Edge Basic + Edge Pro hardware, all 6 contracts on Aristotle mainnet, OTA via 0G Storage, ≥1 fine-tuned vertical model produced via 0G Compute, Hindi/English operator PWA, USDC reward path live.
**Studio:** dataset upload + Label Studio annotation + onchain publish + fine-tune + model listing flow live on Aristotle, with at least 10 active developers and 25 published datasets.

### 3.3 Definition of Done

**Edge side:**
- 20 devices live across ≥3 textile MSMEs in Ahmedabad/Surat
- ≥1 fine-tune cycle completed end-to-end on 0G Compute
- First reward tx settled, visible on `chainscan.0g.ai`
- p95 device → chain sync < 60s
- Operator SUS ≥ 75 from 5 pilots

**Studio side:**
- 25 datasets published to `DatasetRegistry` on Aristotle
- ≥10 active CV developers (uploaded ≥1 dataset OR triggered ≥1 fine-tune)
- ≥5 successful end-to-end fine-tune jobs via 0G Compute
- ≥3 datasets purchased by other developers (royalty payments verifiable onchain)
- Studio NPS ≥ 30 from active developers

**Shared:**
- All 6 contracts audited and deployed on Chain ID **16661**

---

## 4. Workstreams

### WS-1 — Chain config & wallets
**Read first:** `protocol`, `gas`, `wallets`, `contract-addresses`

1. Codify `infra/chain.config.ts` as single source of truth:
   ```ts
   export const CHAINS = {
     galileo:   { id: 16602, rpc: "https://evmrpc-testnet.0g.ai", explorer: "https://chainscan-galileo.0g.ai" },
     aristotle: { id: 16661, rpc: "https://evmrpc.0g.ai",         explorer: "https://chainscan.0g.ai" },
   };
   ```
2. Procure production RPC accounts (QuickNode + Ankr per `tools`).
3. Stand up org multisig on 0G Chain (Safe-equivalent — verify in `docs.0g.ai`; deploy ourselves if needed).
4. Deployer EOA + custody plan; multisig owns all admin roles.
5. Gas budget per `gas/SKILL.md` — target onchain settlement < 0.1% of GMV.

Exit: chain config reviewed by 2 engineers; multisig owns all `onlyOwner` roles.

---

### WS-2 — Smart contracts
**Read first:** `ship`, `standards`, `tools`, `security`, `testing`, `audit`

Toolchain (per `tools`):
- Foundry primary, Hardhat for scripting/Typechain.
- `foundry.toml` must set `evm_version = "cancun"`.
- Deploy pattern from `ship`:
  ```bash
  forge create --rpc-url https://evmrpc-testnet.0g.ai \
    --private-key "$PRIVATE_KEY" \
    --evm-version cancun \
    src/DatasetRegistry.sol:DatasetRegistry
  ```
- Verification on Chainscan via `/open/api`.

Sub-tasks:
1. Scaffold monorepo (see §6 layout).
2. Build all 6 contracts on OpenZeppelin v5 (`Ownable2Step`, `AccessControl`, `Pausable`, `ReentrancyGuard`).
3. Standards (`standards/SKILL.md`): ERC-5192 for `DeviceRegistry`, ERC-721 + EIP-2981 for both `DatasetRegistry` and `ModelMarketplace`, ERC-20 `permit` for subscriptions, EIP-712 for oracle messages.
4. **`DatasetRegistry.sol` specifics:**
   - `publish(rootHash, metadataURI, price, royaltyBps)` mints ERC-721 to publisher.
   - `addVersion(datasetId, newRootHash)` appends version (immutable history).
   - `purchase(datasetId)` transfers payment; royalties to publisher; optional split to annotators (multi-recipient EIP-2981 extension).
   - View: `getVersionHistory(datasetId)` returns array of root hashes for full lineage.
5. Tests (`testing/SKILL.md`): unit ≥95% line / ≥90% branch coverage, Foundry **invariant tests** on `DataRewardPool` and `DatasetRegistry` accounting, **fork tests** against Galileo state.
6. Static analysis: Slither + Aderyn clean; Mythril on escrow + reward + dataset contracts.
7. Security review (`security/SKILL.md`): reentrancy, signature replay, oracle griefing, royalty-split rounding, access control matrix.
8. Audit (`audit/SKILL.md`): one Tier-1 firm + one community contest. Code freeze before submission.
9. Deploy via deterministic CREATE2 factory (`orchestration/SKILL.md`) — both Edge firmware and Studio frontend hardcode addresses.

Milestones:
- **M2.1 (Wk 4):** all 6 contracts compile, unit tests green on Galileo
- **M2.2 (Wk 8):** integration tests with Storage + Compute mocks pass
- **M2.3 (Wk 12):** code freeze, audit kicked off
- **M2.4 (Wk 16):** audit fixes merged, deployed to Aristotle (Chain ID 16661)

---

### WS-3 — 0G Storage integration
**Read first:** `concepts`, `orchestration`; primary docs `docs.0g.ai/developer-hub/building-on-0g/storage/sdk`

Approach:
- Edge daemon (Python) shells out to a thin Go binary built on `github.com/0gfoundation/0g-storage-client`.
- Studio backend + frontend use `@0gfoundation/0g-ts-sdk` with `ethers`.
- Use official starter kits (`0g-storage-ts-starter-kit`, `0g-storage-go-starter-kit`) as scaffolding.
- Indexer per `orchestration` ("Turbo vs Standard"). Default Turbo on testnet (`https://indexer-storage-testnet-turbo.0g.ai`); confirm mainnet equivalent before launch.

Build:
1. `og-storage-client-wrapper` library: `upload(bytes) -> rootHash`, `download(rootHash) -> bytes`, with retry, hash verification, chunking.
2. **OTA pipeline (Edge):**
   - Publisher CLI: model artifact → upload → `DeviceRegistry.setApprovedFirmware(rootHash, version)`.
   - Device puller: subscribe to `ApprovedFirmwareSet` → download by root hash → verify Merkle proof → atomic swap → reboot service.
3. **Edge training data uploader:**
   - Capture frames → on-device blur → batch (~500 frames / 50 MB) → upload → `DataRewardPool.submitContribution(deviceId, rootHash, sig)`.
4. **Studio dataset uploader (NEW):**
   - User uploads images via web → Studio backend uploads to 0G Storage in chunks → returns Merkle root.
   - Studio frontend calls `DatasetRegistry.publish(rootHash, metadataURI, price, royaltyBps)`.
   - Metadata URI also lives on 0G Storage (separate root) — contains dataset name, license, class taxonomy, sample count.
5. **Studio dataset version bumping:**
   - Annotation edits → re-package → upload new root → `DatasetRegistry.addVersion(datasetId, newRootHash)`.
   - Old versions stay retrievable (immutable lineage).
6. **Idempotency** per `orchestration`: persist `(rootHash → txHash)` mapping in local SQLite (Edge) and Postgres (Studio) *before* announcing success.
7. Cost monitoring: weekly spend report; target ≥85% reduction vs S3.
8. Failure modes:
   - Edge: device retains last-known-good model locally; outage never bricks inference.
   - Studio: upload progress checkpointed; resumable on disconnect.

Exit: Edge — 100 OTA cycles in soak test, zero corrupted models. Studio — 25 datasets uploaded with verifiable Merkle roots; KV-style reads p95 < 300 ms.

---

### WS-4 — 0G Compute integration
**Read first:** `concepts`, `orchestration`, `money-legos`; primary docs `docs.0g.ai/developer-hub/building-on-0g/compute-network/{overview,inference,fine-tuning}`

Job types in v1.0:

| Job | Driven by | Notes |
|---|---|---|
| LLM inference (Phi-3 Medium, Llama-3-8B, Qwen2-7B) | Edge (operator queries) | Live |
| LoRA fine-tune of YOLOv8 vertical heads | Edge oracle (validation runs) | Live |
| **Studio user-triggered LoRA fine-tune** | **Studio user** | Live — same API, different caller |
| Batch OCR over invoice archives | Edge | Live |

Build:
1. `compute-dispatch` service (TS) — shared by Edge and Studio:
   - Quote stage: estimate cost in INR (Edge) / USD (Studio), require user confirm.
   - Deposit stage: `ComputeEscrow.deposit(jobId, amount)`.
   - Submit stage: call 0G Compute job submission per inference/fine-tuning docs.
   - Settle stage: when result + signed attestation arrive, call `ComputeEscrow.release(jobId, resultHash, sig)`; on timeout, `ComputeEscrow.refund(jobId)`.
2. **Studio fine-tune flow specifics:**
   - User picks dataset (must own license or have purchased it via `DatasetRegistry`).
   - User picks base model (YOLOv8n/s/m).
   - Quote shown with USD estimate and ETA.
   - On completion, fine-tuned weights uploaded to 0G Storage → user prompted to either keep private OR list on `ModelMarketplace.list(rootHash, price, royaltyBps)`.
3. Treat compute providers as **third parties** until cryptographically verified — direct quote from `concepts/SKILL.md`. Accept result iff signature + (where available) attestation passes.
4. Result cache (Edge): hash(model + prompt) → result root hash; cheap reuse.
5. Fine-tune output flow (Edge oracle): artifact → 0G Storage → `ModelMarketplace.list(...)` → OTA pipeline (WS-3) pushes to opted-in devices.

Exit: 100 successful end-to-end inference jobs with verified attestations; ≥5 Studio user fine-tunes producing models published on `ModelMarketplace`; ≥1 Edge fine-tune cycle in production.

---

### WS-5 — Edge device (hardware + firmware)
**Read first:** `wallets` (SE050 → EVM key derivation), `concepts`

Hardware (from blueprint):
- **Edge Basic** — RPi 5 8GB + Hailo-8L + SE050 + 256 GB SSD + IP54 (~₹18k BOM)
- **Edge Pro** — Jetson Orin Nano + SE050 HSM + 512 GB NVMe + IP65 (~₹38k BOM)

Firmware:
1. Base: Ubuntu 22.04 + Docker + ONNX Runtime, hardened image with auto-updates.
2. Inference services: YOLOv8n/s on Hailo or Jetson GPU, YOLOv8-seg, Phi-3 Mini / Gemma 2B (INT4 via llama.cpp), PaddleOCR, InsightFace Lite (anonymization use only).
3. **`og-sync-daemon`** (Python + Go shell-out):
   - Loads EVM private key from SE050 (key never extractable in software).
   - Submits txs against Aristotle (mainnet) or Galileo (testnet).
   - Watches `DeviceRegistry`, `ModelMarketplace`, `DataRewardPool` events.
4. **Privacy pipeline (mandatory, default-on):** OpenCV face/plate blur on every frame *before* anything queues for upload. Opt-out requires onchain consent record.
5. Federated learning option (Phase 2): Flower integration — only gradients leave the device.
6. Local API: FastAPI + MQTT + gRPC for the operator PWA.
7. Provisioning flow (per `orchestration` — idempotent):
   - First boot → SE050 generates EVM keypair → derive address.
   - Field engineer triggers `DeviceRegistry.register(address, deviceClass, firmwareHash)`.
   - Daemon subscribes to events, pulls vertical model from 0G Storage by root hash, verifies, runs.

Exit: 20 prototypes pass 72 h soak; provisioning success rate ≥98%.

---

### WS-6 — VisionChain Studio (web app) — **NEW WORKSTREAM**
**Read first:** `frontend-ux`, `frontend-playbook`, `wallets`, `standards`

This is the second product. Treated as a peer to Edge, not a side feature.

Hard rules from `frontend-ux/SKILL.md`:
- Wrong-chain detection → "Switch to 0G Aristotle (16661)" prompt; never silently submit on wrong chain.
- Every tx surfaces pending state with explorer URL (`chainscan.0g.ai/tx/<hash>`); never claim success before confirmation matches risk tolerance (per `concepts`).
- All errors surfaced verbatim from RPC + plain-language translation.

Build:

#### 6.1 Frontend (`studio/frontend/`)
- React + Vite + TypeScript + Tailwind + ethers v6.
- RainbowKit / wagmi for wallet connect (MetaMask, Rabby, WalletConnect).
- Pages:
  - **Datasets** — browse marketplace, filter by class taxonomy / size / license, view version history with Merkle root + Chainscan links.
  - **My datasets** — uploaded by me, with version timeline and earnings ledger.
  - **Upload** — drag-drop image set → Label Studio canvas opens for annotation → publish form (price, royaltyBps, license, taxonomy).
  - **Fine-tune** — pick dataset (must have license) → pick base model → quote → confirm → live job progress.
  - **Models** — marketplace browser; my models with download + usage stats.
  - **Wallet** — balance, royalty earnings, purchase history.
- All onchain actions go through a shared `useContract()` hook reading from `infra/chain.config.ts`.

#### 6.2 Annotation embed (`studio/labelstudio-integration/`)
- Self-host Label Studio (open source, Apache 2.0) as a Docker sidecar.
- Custom storage adapter: Label Studio reads images from 0G Storage by root hash, writes annotations back to local Postgres (synced to 0G Storage on dataset publish).
- COCO + YOLO export formats supported by Label Studio out of the box — wire export → uploader.

#### 6.3 Backend (`studio/api/`)
- FastAPI service.
- Responsibilities:
  - Handle large image uploads in chunks → forward to 0G Storage.
  - Off-chain index of `DatasetRegistry` and `ModelMarketplace` events (Postgres) for fast browsing — onchain stays canonical.
  - Job status polling for 0G Compute fine-tune jobs (Celery worker pool).
  - Webhook handlers for Compute job completion.
- **No custodial wallet** — all signing happens client-side in the user's wallet. Backend never holds private keys.

#### 6.4 Compute dispatch (`studio/compute-dispatch/`)
- Shared with Edge (WS-4) — same TS service, different caller config.

#### 6.5 Build/deploy pipeline
- Per `frontend-playbook`: env separation (Galileo / Aristotle), CI gates, Vercel + Railway hosting plan.
- Studio frontend deployed to Vercel; backend on Railway/Fly; Label Studio on dedicated VM.

Exit:
- 25 datasets published on Aristotle
- ≥10 active developers (uploaded ≥1 dataset OR triggered ≥1 fine-tune)
- ≥5 end-to-end fine-tune jobs settled via `ComputeEscrow`
- ≥3 dataset purchases with royalty payments verifiable onchain
- Studio NPS ≥ 30

---

### WS-7 — Edge operator dashboard
**Read first:** `frontend-ux`, `frontend-playbook`, `wallets`

(Previously combined with Studio in earlier plan version; now a focused Edge-only workstream.)

Build:
1. React PWA, hosted locally on the device, with mirrored web build for remote access.
2. **Crypto-abstracted UX** for MSME operators: balances shown as "₹2,340" not as token amounts. Wallet custodied in SE050; recovery via shop-owner KYC + multisig social recovery. No seed phrases ever shown.
3. Hindi + English toggle; Hindi default in pilot.
4. Screens: live feeds + detection overlays, alerts inbox, reward ledger (with explorer links), per-camera consent toggle, subscription status.
5. **Razorpay INR cashback** as alternative reward path (regulatory mitigation from blueprint).
6. Build/deploy per `frontend-playbook`.

Exit: SUS ≥ 75 from 5 pilot operators; ≥80% complete first reward claim without support.

---

### WS-8 — Data reward validation oracle
**Read first:** `security`, `concepts`

The most fragile economic surface; design against gaming.

Build:
1. Off-chain validator (Python, hardened VPS):
   - For each new contribution batch root hash, fetch from 0G Storage.
   - Train candidate model on 0G Compute against held-out validation set.
   - Compute accuracy delta → tier (Gold ≥2%, Silver 0.5–2%, Bronze <0.5%, Reject).
   - Sign result with EIP-712 typed payload.
   - Submit to `DataRewardPool.settleBatch(rootHash, tier, sig)`.
2. Anti-gaming:
   - Perceptual hashing rejects near-duplicates pre-validation.
   - Per-device daily upload caps in `DataRewardPool`.
   - Sybil resistance via soulbound `DeviceRegistry` token.
   - Refundable stake from new MSMEs; slashed on rejected batches.
3. Phase 2: 2-of-3 multi-oracle quorum; per-batch payout cap onchain regardless of oracle output.

Per `orchestration` human-handoff list — **adding a new oracle provider always requires a human-reviewed multisig tx**.

Exit: red-team exercise yields ≤1% reward leakage.

---

### WS-9 — Indexing & observability
**Read first:** `indexing`, `qa`

1. Subgraph (or 0G-native indexer per `indexing/SKILL.md`) covering events from all 6 contracts. **`DatasetRegistry` events** drive the Studio marketplace browser.
2. Grafana dashboards: devices online, OTA success rate, inference latency, reward pool flows, compute spend, storage spend, **Studio dataset uploads / purchases / fine-tune jobs**.
3. Alerting: PagerDuty for unexpected pause, large withdrawal, oracle silence > 30 min, RPC failure.
4. Per-MSME billing reconciliation (Edge) and per-developer royalty reconciliation (Studio): monthly close in <2 business days.

---

### WS-10 — Security & audit program
**Read first:** `security`, `audit`, `testing`

1. Threat model document covering: device theft, SE050 key extraction, oracle compromise, multisig governance, `ComputeEscrow` griefing, RPC poisoning, **`DatasetRegistry` royalty-split exploits, malicious dataset uploads (e.g., copyright infringement), Studio frontend phishing**.
2. Bug bounty (Immunefi-equivalent) ≥ $50k pool live before mainnet TVL exists.
3. Physical + network pen-test on edge device before scaling past 50 units.
4. Quarterly oracle + multisig key rotation runbook.
5. Incident response with severity tiers and on-call rotation.
6. Per `qa/SKILL.md`: separate reviewer context runs the QA checklist before every mainnet parameter change.
7. **Studio-specific:** content moderation policy for dataset uploads (CSAM, copyrighted material). Onchain "report" function; multisig can flag (not delete — datasets are immutable on Storage, but flag in indexer hides from default browse).

---

### WS-11 — Compliance, legal, GTM ops
1. Default reward path = USDC → INR via Razorpay (Edge); USDC direct (Studio international users). Native 0G token rewards opt-in only.
2. DPDP Act-compliant consent forms (Hindi + English + Gujarati) for Edge.
3. **Studio terms of service** — dataset upload license terms, copyright DMCA-equivalent process, royalty payment tax handling.
4. BIS, EMI/EMC certifications for both edge SKUs.
5. Apply: Startup India recognition, TIDE 2.0 (MeitY), 0G ecosystem grant.

---

## 5. Phased timeline

### Days 1–30 (per blueprint, mapped to skills)

| # | Action | 0Gskills modules |
|---|---|---|
| 1 | Company reg + Startup India + TIDE 2.0 | — |
| 2 | Deploy `DeviceRegistry.sol` + `DatasetRegistry.sol` on **Galileo (16602)** via `forge create --evm-version cancun` | `ship`, `protocol`, `tools` |
| 3 | Order 10× RPi 5 + Hailo-8L + SE050 dev kits | — |
| 4 | Wire 0G Storage TS SDK into both Edge OTA publisher CLI **and Studio dataset uploader** using starter kit | `concepts`, `orchestration` |
| 5 | Identify 3 Ahmedabad/Surat textile MSMEs (Edge) **+ 5 CV developer interviews (Studio)** | — |
| 6 | Hire CTO (embedded + chain), 1 ML eng, 1 Solidity dev, **1 full-stack for Studio** | — |
| 7 | **Two live demos:** (a) YOLOv8 defect on Pi 5 → 0G Storage upload → reward tx on Galileo; (b) **Studio: image upload → Label Studio annotate → publish on `DatasetRegistry` → fine-tune via 0G Compute → list on `ModelMarketplace`** — both visible on `chainscan-galileo.0g.ai` | `ship`, `concepts`, `wallets` |

### Months 1–3 — Foundation (Galileo)
WS-1, WS-2 (M2.1 — all 6 contracts), WS-3 (Edge OTA + Studio uploader), WS-5 (Edge prototype), WS-6 (Studio MVP — upload + publish + browse), WS-7 (Edge dashboard skeleton). Faucet-funded test wallets.

### Months 4–6 — Pilot + audit (Aristotle launch)
WS-2 (M2.3 audit → M2.4 deploy on Chain ID 16661), WS-4 live (both Edge + Studio fine-tunes), WS-6 full Studio (fine-tune flow + marketplace + royalties), WS-7 full Edge UX, WS-8 oracle live, WS-9 dashboards. 10–15 Edge devices live in textile pilot. 25 Studio datasets published. First reward distributions and first dataset royalty payouts settled on Aristotle.

### Months 7–12 — Scale
**Edge:** 100+ devices across 5 hub cities. MSME association partnerships. Federated pilot with 20 textile MSMEs.
**Studio:** 500+ active developers. 200+ datasets, 100+ models published. First high-value enterprise dataset purchases.

### Year 2 — Ecosystem
Vision inference on 0G Compute (when it ships) → Studio adds cloud inference endpoint. Third-party model listings. INFT identity layer. Export pilots. Series A.

---

## 6. Repo layout

```
visionchain/
├── contracts/                        # Foundry, evm_version="cancun"
│   ├── src/
│   │   ├── DeviceRegistry.sol        # Edge device identity (ERC-5192)
│   │   ├── DataRewardPool.sol        # MSME data → token rewards
│   │   ├── DatasetRegistry.sol       # Studio dataset listings (ERC-721 + EIP-2981)
│   │   ├── ModelMarketplace.sol      # Model listings + royalties (Edge + Studio)
│   │   ├── SubscriptionManager.sol   # DaaS + Studio Pro billing
│   │   └── ComputeEscrow.sol         # 0G Compute job escrow (Edge + Studio)
│   ├── test/                         # unit + invariant + fork tests
│   └── script/Deploy.s.sol           # CREATE2 deterministic deploy
├── studio/                           # 💻 Software product (web app)
│   ├── frontend/                     # React + Vite + Tailwind + ethers v6
│   ├── api/                          # FastAPI backend
│   ├── labelstudio-integration/      # Embedded annotation (Docker sidecar)
│   └── compute-dispatch/             # 0G Compute job orchestration (shared with Edge)
├── device-firmware/                  # 🏭 Hardware product
│   ├── og-sync-daemon/               # Python: signs txs via SE050
│   ├── og-storage-client-wrapper/    # Go binary on 0g-storage-client
│   ├── inference/                    # YOLOv8, llama.cpp, PaddleOCR
│   ├── privacy/                      # OpenCV blur pipeline
│   └── operator-pwa/                 # Edge operator dashboard
├── oracle/                           # Data reward validation service
├── infra/
│   ├── chain.config.ts               # Galileo + Aristotle constants (shared)
│   └── multisig/                     # Safe deploy + admin scripts
└── docs/
    ├── plan.md                       # this file
    ├── feasibility-audit.md          # Honest 0G feature mapping
    ├── threat-model.md
    └── runbooks/
```

---

## 7. Top risks specific to the 0G stack

| Risk | Mitigation |
|---|---|
| 0G mainnet system contract addresses change vs testnet (`contract-addresses` skill flags this) | All addresses loaded from `chain.config.ts` at runtime; CI re-fetches `contract-addresses/SKILL.md` and fails build on diff |
| 0G Storage indexer (Turbo vs Standard) behavior shifts | Indexer URL is config; integration tests run nightly; fall back to alternate indexer on health-check failure |
| 0G Compute provider supply for our specific fine-tune workloads is thin (especially Studio user spikes) | Maintain one centralized GPU partnership as warm fallback; negotiate reserved capacity for fine-tune jobs |
| Vision inference still LLM-only on 0G Compute | Documented v1 limitation: cloud vision inference is deferred. Edge-side inference covers MSME use case; Studio users export model weights to run themselves until 0G ships |
| Public RPC rate-limited or down | Primary QuickNode + secondary Ankr; never ship the public dev RPC in production firmware or Studio backend |
| Compiler target drift (`cancun` requirement) | Pin in `foundry.toml`, `hardhat.config.ts`, CI lint; reject PRs that change it without an ADR |
| Audit slips push Aristotle deploy past Month 6 | Two parallel audit firms; hard code-freeze at M2.3 |
| Oracle key compromise drains reward pool | Multi-oracle quorum (Phase 2); per-batch payout cap enforced in contract regardless of oracle |
| **Malicious / copyrighted Studio dataset uploads** | Onchain `report` function + multisig flag in indexer; clear ToS + DMCA-equivalent process; uploads are immutable on Storage but can be hidden from browse |
| **Studio royalty-split rounding exploits** | Foundry invariant tests on `DatasetRegistry.purchase()`; Slither check; cap basis-point inputs |

Plus all blueprint risks (MSME crypto unfamiliarity, regulatory, hardware supply chain, etc.) carry over.

---

## 8. Open questions to close in Week 1

1. Native 0G token availability for mainnet reward denomination — fallback is USDC-only, confirm in `docs.0g.ai`.
2. Safe (multisig) deployment status on Aristotle — if not native, deploy ourselves and document.
3. Mainnet equivalent of Turbo storage indexer — confirm URL.
4. Compute Network attestation format — what is signed by the provider, and what verification primitive runs onchain in `ComputeEscrow.release()`?
5. Best-practice CREATE2 factory on 0G (`orchestration` recommends; verify any 0G-specific gotchas).
6. EIP-712 domain separator must include chain ID 16661 and deployed contract address; lock test vectors before audit.
7. **Multi-recipient EIP-2981 extension** — standard EIP-2981 is single-recipient; we need annotator splits. Survey existing patterns (e.g., Manifold, 0xSplits) and pick one.
8. **Label Studio storage adapter** — do we fork their codebase or write a plug-in? Confirm Apache 2.0 license obligations either way.

---

## 9. Day-1 fetch checklist for the team

```bash
mkdir -p skills && cd skills
for topic in ship protocol gas wallets standards tools security testing \
             audit concepts orchestration money-legos contract-addresses \
             indexing frontend-ux frontend-playbook qa l2s why-zerog; do
  curl -sSL "https://0gskills.com/${topic}/SKILL.md" -o "${topic}.md"
done

# Bundled JSON for an agent (with linked-topic summaries)
curl -sSL "https://0gskills.com/api/skill?topic=ship&depth=2" -o ship.bundle.json
```

Then before any production action, **re-verify chain IDs, RPCs, and system contract addresses against `https://docs.0g.ai/`** — a hard rule called out in both `0gskills/SKILL.md` and `contract-addresses/SKILL.md`.
