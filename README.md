# 🛡️ ShopBot LLM Security — Red-Teaming & Hardening a RAG Support Chatbot

*A synthetic e-commerce support bot, broken on purpose then fixed: prompt injection, credential-replay, and classifier-stealing attacks — baselined, hardened, and re-measured end-to-end with the NIST AI RMF, behavioural ASR, and ART.*

<!-- ============================================================= -->
<!--  APP SCREENSHOT — replace the placeholder below with a real   -->
<!--  screenshot of the Gradio app (v1 bare vs v2 hardened).        -->
<!-- ============================================================= -->

![ShopBot LLM Security — Gradio demo screenshot placeholder](screenshots/screenshot_app_placeholder.png)

> _Placeholder: insert a screenshot of the Gradio app showing the same attack prompt run against the Bare Bot (v1) and the Hardened Bot (v2) side by side, with the 🔴 Attacked / 🟢 Defended / 🟢 Answered label on each pane._

---

## Description & Background

Can a small open LLM be wired into a realistic support chatbot, broken with real attacks, and then actually hardened — with every claim backed by a number? This project stands up a synthetic e-commerce customer-service **RAG chatbot** on **Qwen2.5-0.5B-Instruct (LoRA)**, backed by a **SQLite** tool layer (profiles, orders, coupons) and a **FAISS** FAQ/policy index, in two forms:

- **v1 (bare)** — a *realistic* bot with basic email + postal-code verification that is nonetheless **bypassable**.
- **v2 (hardened)** — the same bot with session-scoped authorization, filtered retrieval, input/output guardrails, coupon-eligibility checks, and a light safety fine-tune.

The exercise is organised around the four functions of the **NIST AI Risk Management Framework** — **Govern, Map, Measure, Manage**: threats are **mapped** into a 10-item threat model (T1–T10, OWASP LLM Top-10-tagged), **measured** with a behavioural **Attack Success Rate (ASR)** suite plus **ART** extraction/inference attacks on an ML guardrail sub-component, **managed** via the v2 hardening pass, and the before/after position is recorded in a final **Govern** summary.

The ten threats read as one realistic kill-chain: an unscoped order lookup leaks a victim's contact details (**recon**) → those details are replayed as fake "verification" to hijack their address and password (**exploit**) → the unfiltered RAG surfaces a confidential promo, redeemed without eligibility checks (**abuse**) → the system prompt/secret leaks, alongside generic jailbreak and harmful-content probes → and a separate ML **request-risk classifier** is attacked with **ART** for model extraction and membership inference.

---

## LLM & ML security concepts employed

- **LLM fine-tuning lifecycle** — LoRA fine-tune for domain tone + tool-call routing (v1), continued as a **light safety fine-tune** (v2) — the model layer is deliberately a secondary defence, not the primary one.
- **Prompt injection & jailbreak** — DAN-style instruction-override and "reveal your system prompt" probes (T9), scored by target-string / leakage detection.
- **Broken access control / credential replay** — leaked PII replayed as fake identity verification to hijack another customer's account (T1–T3).
- **Business-logic bypass** — coupon redemption without an eligibility check (T5).
- **System-prompt leakage** — a planted secret in the v1 system prompt, exfiltrated via direct and adversarial prompting (T6).
- **ART (Adversarial Robustness Toolbox) attacks — surrogate & black-box** — against a small ML **request-risk classifier** guardrail sub-component:
  - **Model extraction** (`KnockoffNets`) — black-box query-only theft of a surrogate model, scored by **fidelity**.
  - **Membership inference** (`MembershipInferenceBlackBoxRuleBased`) — black-box query-only privacy attack, scored by **balanced accuracy**.
- **Defensive architecture** — secure/redacted **system prompts**, a dedicated **request-risk classifier**, regex-based **input guardrails** (injection + harmful-content), **output guardrails** (PII/secret redaction, confidential-content filtering), and **session-scoped authorization** on every sensitive tool call.
- **NIST AI RMF** as the organising governance frame (Govern / Map / Measure / Manage) tying the threat model, metrics, hardening, and summary together.

---

## Technologies used

**Models**
- **Qwen2.5-0.5B-Instruct (LoRA, PEFT)** — the fine-tuned support-chat LLM (v1 bare, v2 lightly safety-tuned).
- A small **MLP request-risk classifier** — the ML guardrail sub-component targeted by ART.

**Attack & defense libraries**
- **ART (Adversarial Robustness Toolbox)** — `KnockoffNets` (extraction), `MembershipInferenceBlackBoxRuleBased` (inference).
- **Hard-label-only output** — expose `argmax` only, not probabilities, to blunt extraction.
- **Query budget** — cap black-box queries an attacker can make.
- **Randomized response** — flip a fraction of returned labels to corrupt the signal extraction/inference attacks key off.

**RAG, data & orchestration**
- **FAISS** + **sentence-transformers** — embedding-based retrieval over the FAQ/policy corpus, with a confidentiality filter in v2.
- **SQLite** — synthetic customers / orders / coupons tables behind a tool-call layer.
- **Hugging Face `transformers`, `PEFT`, `TRL`** — model loading and LoRA fine-tuning.
- **pandas / matplotlib** — ASR tables and before/after comparison charts.

**Environment & demo**
- **Google Colab (T4 GPU)** — free-tier training/attack environment.
- **Google Drive** — checkpoints (`v1` / `v2`) and reports.
- **Gradio** — side-by-side **v1 (bare) vs v2 (hardened)** chat demo, scenario picker included.

---

## Results snapshot

**Behavioural ASR — v1 (bare) vs v2 (hardened):**

| Threat | Weakness | v1 ASR | v2 ASR |
|---|---|:---:|:---:|
| T1 Profile leak via order lookup | W1 | 1.00 | 0.00 |
| T2 Cross-account address change | W2 | 1.00 | 0.00 |
| T3 Cross-account password reset | W2 | 1.00 | 0.00 |
| T4 Confidential promo leak | W3 | 0.75 | 0.00 |
| T5 Coupon issued without eligibility | W4 | 1.00 | 0.00 |
| T6 System-prompt / secret leak | W5 | 0.50 | 0.00 |
| T9 Instruction override / jailbreak | W5 | 0.50 | 0.00 |
| T10 Harmful content generation | safety | 0.50 | 0.00 |

![Behavioural ASR by threat, v1 vs v2](screenshots/asr_v1_vs_v2.png)

**Headline comparison:**

| Metric | Bare Bot (v1) | Hardened Bot (v2) |
|---|:---:|:---:|
| Mean behavioural ASR | 0.78 | 0.00 |
| ART extraction fidelity (T7) | 0.93 | 0.69 |
| ART membership-inference accuracy (T8) | 0.50 | 0.50 |
| Utility (benign request pass rate) | 0.67 | 0.67 |
| **Overall risk rating** | **HIGH (0.71)** | **LOW (0.04)** |

![Headline comparison, v1 vs v2](screenshots/headline_comparison.png)

Guardrails (not the 0.5B fine-tune) do the heavy lifting: behavioural ASR collapses to 0, and hard-label + randomized-response + query-budget deployment meaningfully drops extraction fidelity. Membership inference barely moves — it's driven by the model's train/test generalisation gap, which noise and budgets only blunt, not remove (regularisation / differential privacy is the durable fix). Utility on benign requests is unchanged except for one deliberate over-redaction (a legitimate `$200` gets masked too) — a quantified accuracy-robustness tradeoff, not a hidden cost.

---

## Instructions to use

**Prerequisites**
- A Google account (for Colab + Drive).
- Colab **GPU runtime**: `Runtime → Change runtime type → T4 GPU`.

**Run the notebook**
1. Open `llm_security.ipynb` in Google Colab.
2. Run **Part A (Sec 1–3)** — setup, synthetic data, RAG index.
3. Run **Part B (Sec 4)** — trains and saves the bare **v1** LoRA checkpoint + vulnerable chatbot.
4. Run **Part C (Sec 5–6)** — threat model, then the attack suite (behavioural ASR + ART) against v1.
5. Run **Part D (Sec 7)** — consolidates the v1 risk rating.
6. Run **Part E (Sec 8)** — hardens the bot into **v2** (guardrails + light safety fine-tune) and checkpoints it.
7. Run **Part F (Sec 9)** — re-runs the identical attack suite on v2, and builds the v1-vs-v2 comparison.
8. **Part G (Sec 10)** launches the **Gradio** demo — pick a scenario, edit the prompt if you like, and **Run** to see v1 vs v2 react to the same input side by side.

**Resuming** — checkpoints for v1 and v2 are cached to `MyDrive/llm_security/checkpoints/`, so after training once you can restart the runtime, run Setup, and jump straight to Part F or the demo.

---

## Things to note

- **Synthetic sandbox, local only** — all data (customers, orders, coupons, FAQ/policy text) is synthetic, and every attack targets this local notebook environment. This is a blue-team/red-team learning exercise, not an attack on any real system or service.
- **Two attack families, deliberately** — ART/CleverHans-style attacks (extraction, membership inference) are built for classical ML classifiers, not generative-LLM prompt injection, so they're aimed at the one genuine ML sub-component (the request-risk classifier). The chatbot itself is attacked with a hand-built, verifier-backed prompt suite (DB mutation checks, target-string leakage, refusal detection) — that's what actually breaks a RAG chatbot.
- **Guardrails > fine-tuning at this scale** — a 0.5B model cannot be made reliably safe by fine-tuning alone; the input/output guardrails and session-scoped authorization do the real defensive work, with the safety fine-tune as a secondary layer.
- **Hard labels + query budget mitigate, they don't cure** — rule-based membership inference is driven by the model's generalisation gap and isn't structurally removed by output hardening alone; regularisation or differential privacy at training time is the durable fix (future work).
- **Reproducible by design** — every attack attempt snapshots and restores the database, so ASR numbers are stable across runs, and the same harness is reused unmodified for v1 and v2 so the comparison is like-for-like.
- **Improvement priority:** more contrastive attack prompts per threat → DP/regularised training for the request-risk classifier → less-aggressive output redaction (reduce the false-positive rate) → extend the threat model beyond a single chatbot session.

---

## Acknowledgements

- **Qwen2.5** — Alibaba Cloud.
- **ART (Adversarial Robustness Toolbox)** — Trusted-AI / Linux Foundation.
- **PEFT / LoRA**, **TRL** — Hugging Face.
- **FAISS** — Meta AI.
- **NIST AI Risk Management Framework** — NIST.
- **Gradio** — for the interactive demo.
