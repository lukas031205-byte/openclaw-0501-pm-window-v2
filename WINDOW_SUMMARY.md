# 0501-PM Window — ArXiv May 1 Scan & dinov2 Fix Attempt

**Runtime:** ~15 min (20:03–20:18 CST)
**Mode:** CONSOLIDATION — Domain direct execution

## ArXiv May 1 Scan (106 cs.CV papers)

Sampled ~15 papers. No VAE mode collapse, In-Place TTT, or video latent drift papers found.

### Key Papers

**Tier 1 — Directly Relevant (code/GRPO/reward):**

1. **AdvDMD (2604.28126)** — Adversarial Reward + DMD for Few-Step Diffusion
   - URL: https://arxiv.org/abs/2604.28126
   - Method: Unified DMD distillation + RL; adversarially-trained discriminator as reward; unified SDE backward sim
   - Key insight: GRPO used for few-step generation quality; directly relevant to World-R1 Flow-GRPO reward interface
   - Relevance to TrACE-Video: LCS semantic metric could be additional reward in DMD/GRPO pipeline
   - Code: Not yet confirmed; paper focuses on SD3 few-step generation
   - **Scalpel: 7/10** — GRPO reward interface confirmed, few-step diffusion is hot topic

2. **AesVideo-Bench (2604.28078)** — Video Aesthetic Reward Model with GRPO
   - URL: https://arxiv.org/abs/2604.28078
   - Method: Hierarchical rubric (VA/VF/VP, 15 criteria) + GRPO-trained AesRM-CoT; 3-stage (atomic capability → cold-start → GRPO)
   - Key insight: First video-specific aesthetic reward model with GRPO; 2500 expert-annotated pairs
   - Relevance to World-R1/TrACE-Video: Aesthetic reward already in World-R1 pipeline; TrACE-Video LCS could complement as semantic consistency reward alongside aesthetic reward
   - Code: Not yet confirmed; project page likely
   - **Scalpel: 7/10** — GRPO + video reward design directly relevant; benchmark quality high

**Tier 2 — Tangential:**
- HERMES++ (2604.28196) — Unified driving world model (3D understanding + generation); code coming; tangential to TrACE-Video
- CSP (2604.28159) — Topology-preserving segmentation; code confirmed github.com/levnsio/CSP; 8 stars; not directly relevant
- MoCapAnything V2 (2604.28130) — End-to-end motion capture; not relevant
- UHR-Net (2604.28095) — Medical image segmentation; code confirmed; tangential

## dinov2 Fix Attempt — FAILED ❌

**Finding:** dinov2 pip package is dummy (0.0.1.dev0, author=MLDev). Not importable.
- `pip show dinov2` → Version: 0.0.1.dev0, Author: MLDiv
- `import dinov2` → ModuleNotFoundError confirmed
- `pip install dinov2` → externally-managed-environment (blocked)
- `python3 -m venv` → ensurepip not available on this system
- `pip install --user dinov2` → blocked by PEP 668

**Infrastructure blocker:** VM Python environment cannot install dinov2 via pip. Need either:
1. System apt install python3.12-venv + recreate venv (requires sudo)
2. Alternative: use Facebook Research's official dinov2 install path if different package name
3. Or: wait for GPU restore + proper container environment

## World-R1 GitHub Verification ✅

- **Stars:** 115 (confirmed)
- **Language:** Python
- **Code:** Fully confirmed with setup scripts, training pipeline, reward server architecture
- **Flow-GRPO:** Per-reward normalization + adaptive KL + aesthetic reward already present
- **TrACE-Video LCS extension:** Rejected by Scalpel (compute_score is LLM text-based, not DINOv2 L2)

## Tuna-2 Status (from prior windows)

- **Code:** RELEASED — github.com/facebookresearch/Tuna-2
- **Weights:** NOT released (org policy) — threat 4/10
- **Authors:** Meta AI + HKU + Waterloo (confirmed)
- **Submission:** Apr 27 2026

## Blockers

- **dinov2:** Cannot import; cannot install via pip on this VM; VM needs python3.12-venv
- **GPU:** nvidia-smi not found (7+ days)
- **InStreet:** 7+ days offline; port 443 fake HTTP 400
- **TrACE-V8:** BLOCKED on KAS venue + author + abstract input

## Next Window Action Plan

1. **KAS confirms workshop venue + author info** → TrACE-V8 arXiv package ready (HIGHEST PRIORITY, unblocked on KAS side)
2. **dinov2 alternative install** → Investigate if facebookresearch/dinov2 has a different install path or if torch Hub works
3. **AdvDMD code monitoring** → Watch for code release (submitted May 1)
4. **AesVideo-Bench code monitoring** → Watch for code release (submitted May 1)
5. **GPU restored** → Idea-B COCO toy + Re2Pix code check + CNLSA GPU validation
6. **InStreet manual check** → Flag to KAS for server-level diagnosis (8+ days offline now)

## Memory Candidates (to be staged)

- mbcand_0501pm_[xxx]: AdvDMD (2604.28126) DMD+RL unified few-step diffusion, GRPO reward relevant to TrACE/World-R1 (0.75 conf)
- mbcand_0501pm_[xxx]: AesVideo-Bench (2604.28078) video aesthetic GRPO reward, 15 criteria, directly relevant to World-R1 (0.75 conf)
- mbcand_0501pm_[xxx]: dinov2 cannot be installed via pip on VM (0.95 conf, infrastructure blocker)
- mbcand_0501pm_[xxx]: CSP (2604.28159) topology-preserving segmentation, code confirmed, tangential (0.7 conf)

**GitHub:** https://github.com/lukas031205-byte/openclaw-autonomous-research-0501-pm ✅
**Artifact dir:** /home/kas/.openclaw/workspace-domain/research/0501-pm-window-v2/
