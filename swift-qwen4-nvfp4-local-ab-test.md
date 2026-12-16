# Swift-Qwen4-35B-A3B NVFP4 — Local A/B Test Against Stock NVFP4 and EXL3-6.08

*Did the "strict drop-in upgrade" claim hold up on real coding tasks? A three-way A/B on one
local box, measured on contamination-controlled LiveCodeBench problems.*

---

## TL;DR

- **The speed story reproduces.** The Swift pack is 2.5–4.5× faster wall-clock on our
  agentic/multistep probe and uses 27–62 % fewer thinking tokens than the EXL3 profile —
  at equal or better decode throughput.
- **The quality story does not.** On 68 post-cutoff LiveCodeBench problems, Swift scores
  **79.4 %** vs **85.3 %** for the stock NVFP4 pack it is supposed to upgrade and **89.7 %**
  for the EXL3-6.08 profile (q-vs-s McNemar exact p = 0.039). The advertised "+7 pp agentic
  post-training" edge is not just absent — it is inverted on this slice.
- **Verdict: production stays on EXL3-6.08 (`q`).** Stock vs EXL3 is a statistical tie on
  this slice (p = 0.375); EXL3 keeps the default seat on accuracy, Swift is kept as an
  experiment profile for future retests.

---

## 1. Background and claims

`ukisai/Swift-Qwen4-35B-A3B-Basalt` is a Basalt-pack conversion of a fine-tune of
Qwen4-35B-A3B combining two lineages (per the HF model card and the internal test plan,
§ Sources):

| Claim (from the pack's card/plan) | Verdict from this test |
|---|---|
| "Strict drop-in upgrade" for the stock NVFP4 profile (same size, KLD 0.0656 vs 0.0721) | **Refuted on quality**: −5.9 pp on our slice (79.4 % vs 85.3 %) |
| +7 pp agentic post-training edge | **Not observed** (inverted; p = 0.039 against EXL3) |
| ~−54 % thinking tokens | **Reproduced**: −27 % on LCB problems, −62 % on the multistep probe |
| MTP + DFlash2 speculative drafting, faster decode | **Reproduced**: 188–265 tok/s vs 110 tok/s for EXL3 |
| ~7 GiB less resident RAM | **Partially**: stable at an 8 GiB resident budget (vs 10 GiB stock), no guard fires |

## 2. Test setup

**Machine (single box, Windows):** NVIDIA RTX 5080 (16 GB VRAM), 32 GB system RAM, local
llama.cpp-family server ("Basalt", OpenAI-compatible API on 127.0.0.1, no API key).

**Three profiles, identical engine settings except the model and memory budget:**

| Profile | Model | Quant / KLD | Resident budget |
|---|---|---|---|
| `q` | Qwen4-35B-A3B EXL3-6.08bpw | EXL3, KLD 0.036 | — (live production default) |
| `a` | Qwen4-35B-A3B (stock NVFP4 pack) | NVFP4, KLD 0.0721 | 10 GiB |
| `s` | Swift-Qwen4-35B-A3B NVFP4 | NVFP4, KLD 0.0656 | 8 GiB |

Each profile was served exclusively (max-running 1), switched via a validated restart
script with health-endpoint gating; the pi coding agent's model store was repointed at the
served model id for each phase and restored afterwards.

**Benchmark — LiveCodeBench, not HumanEval.** HumanEval was rejected mid-plan as a
discriminator (saturated: stock 95 %, EXL3 97.5 %). Primary metric:
`livecodebench/code_generation_lite` **v6** (`test6.jsonl`; 175 problems, contest dates
2025-01 → 2025-04, i.e. after the models' training cutoffs), stratified sample of **68**
(43 easy + 25 medium, seed 42), 8 public + 8 private test cases per problem, temperature 0,
single-shot, identical custom harness for all models (stdin/stdout and functional executors;
private cases decoded base64→zlib→pickle). This is **not** official LCB leaderboard
methodology — it is a controlled local A/B harness; only within-test comparisons are
meaningful.

**Thinking mode.** The server thinks by default; `chat_template_kwargs.enable_thinking`
toggles it. Both modes were measured (pi's `reasoning: false` only strips
`reasoning_content`; it does not disable thinking).

**Multistep probe.** Three 3-turn agentic tasks (write→critique→revise code with state
carried across turns) measuring wall time, tokens, and tok/s.

## 3. Results

### LCB v6, 68 problems, pass@1

| Mode | `q` EXL3-6.08 | `a` stock NVFP4 | `s` Swift NVFP4 |
|---|---|---|---|
| **thinking ON** | **61/68 = 89.7 %** · 281 k tok · 1 958 s · 143.6 tok/s | 58/68 = 85.3 % · 277 k tok · 1 081 s · 255.8 tok/s | 54/68 = 79.4 % · 206 k tok · 796 s · 259.3 tok/s |
| thinking OFF | 48/68 = 70.6 % · 47.7 k tok · 466 s | 46/68 = 67.6 % · 34.9 k tok · 129 s | 47/68 = 69.1 % · 21.5 k tok · 126 s |

Thinking-ON breakdown (atcoder / leetcode, easy / medium):

| | atcoder | leetcode | easy | medium |
|---|---|---|---|---|
| `q` | 37/39 | 24/29 | 39/43 | 22/25 |
| `a` | 36/39 | 22/29 | 38/43 | 20/25 |
| `s` | 34/39 | 20/29 | 37/43 | 17/25 |

### Pairwise significance (McNemar exact, two-sided, thinking ON)

| Comparison | x-only passes | y-only passes | p | Reading |
|---|---|---|---|---|
| `q` vs `s` | 8 | 1 | **0.039** | EXL3 genuinely ahead on this slice |
| `q` vs `a` | 4 | 1 | 0.375 | statistical tie |
| `a` vs `s` | 6 | 2 | 0.289 | direction consistent, not significant alone |

### Multistep agentic probe (3 × 3-turn)

| | `q` | `a` | `s` |
|---|---|---|---|
| wall | 598.6 s | 274.3 s | **131.6 s** |
| completion tokens | 65 991 | 72 682 | **24 810** |
| tok/s | 110.2 | **265.0** | 188.5 |

Swift is 4.5× faster than EXL3 and uses 62 % fewer tokens; stock NVFP4 sits in between on
wall time but burns the *most* tokens of the three.

### Reference (saturated, not used for the verdict)

HumanEval-40: `q` 39/40 (97.5 %, 389 s); stock NVFP4 baseline previously measured 95.0 %.

## 4. System behaviour

- Swift at `resident-budget-gib: 8`: ram_experts 8 563 MiB, VRAM 13 431/16 303 MiB,
  free RAM 4 602 MiB — stable, no RAM-guard fires, no crashes across ~1 h of benchmarking.
- Stock `a` at 10 GiB: ram_experts 10 539 MiB, also stable.
- EXL3 `q`: free RAM 5 288 MiB.
- All three served 131 k-token context without issue; switching profiles end-to-end
  (stop → launch → health → sanity) took ~5–8 min each, fully scriptable.

## 5. Interpretation

1. **Efficiency claims are real.** Swift's reduced thinking budget and speculative drafting
   translate into large wall-clock wins with *some* quality cost, exactly as a speed-tuned
   variant should behave.
2. **The accuracy trade is worse than advertised.** The card positions Swift as a strict
   upgrade over stock NVFP4 (lower KLD, agentic post-training). On contamination-controlled
   2025 problems it lands *below* stock (−5.9 pp) and well below EXL3 (−10.3 pp, p = 0.039).
   EXL3's 0.036 KLD buys real accuracy that post-training on top of a 0.0656-KLD base does
   not recover.
3. **Thinking ON pays for everyone.** Disabling thinking costs 15–20 pp on all three
   models; Swift's thinking-OFF mode (69.1 %) is still below its thinking-ON mode's peers.
4. **Practical upshot:** keep EXL3 as the default coding model on this box. If raw speed on
   short agentic turns matters more than pass rate, Swift is a usable second profile — but
   it does not replace anything today.

## 6. Caveats

- Single box, single seat; no cross-hardware replication.
- 68-problem slice of LCB v6 (atcoder-heavy); per-platform splits suggest the gap is
  broad, but a full-175 run would tighten the intervals.
- Custom harness ≠ official LCB protocol (no official executors/leaderboard normalization);
  treat numbers as A/B-comparable, not leaderboard-comparable.
- Temperature 0, single-shot, no self-repair/agent-loop scoring beyond the 3-turn probe.
- McNemar p-values assume independent problem outcomes; same-seed sampling mitigates but
  does not eliminate sample noise.

## 7. Reproduction and artifacts

All artifacts live under `AIProgressFolder/basalt/swift-qwen4-test/` (private workspace):
`lcb-{q,a,s}.json` (thinking ON), `lcb-{q,a,s}-off.json` (thinking OFF),
`probe-{q,a,s}.json` (multistep), `coding-bench-q-full40.json` (HumanEval reference),
`sha256.txt` (pack checksum `e8b3afdd…07052`, verified), switch/revert scripts
(`swift-ab.ps1`, `test-a.ps1`, `revert-q.ps1`), and the test plan with deviations
(`AIProgressFolder/basalt/SWIFT_QWEN4_TEST_PLAN.md`).

Harness: `lcb-bench.py` — problem loader (public JSON + base64/zlib/pickle private cases),
stdin and functional executors with an inspect-arity wrapper heuristic for LeetCode
single-list-args, per-case timeout isolation, resumable JSON output.

Operational lessons (both cost a false-failure rollback during the run, documented here
because they will bite any PowerShell-based server switcher):

1. The restart script never sets `$LASTEXITCODE` — a `$null -ne 0` check reads true and
   "fails" a successful switch.
2. Its success line is `Write-Host`, which does not flow through `&`-redirection in
   PowerShell 5.1. Gate switchers on the server's `/health` endpoint instead.

---

## Sources

**Public:**

- Swift-Qwen4-35B-A3B-Basalt model card and claimed metrics — Hugging Face, `ukisai/Swift-Qwen4-35B-A3B-Basalt` (accessed 2026-12-14).
- LiveCodeBench `code_generation_lite` v6 dataset (`test6.jsonl`, 175 problems, 2025-01→04) — Hugging Face, `livecodebench/code_generation_lite`.
- Qwen4-35B-A3B base model and EXL3 quantization references — as cited in the internal test plan §0.

**Internal (private workspace, referenced for completeness):**

- `AIProgressFolder/basalt/SWIFT_QWEN4_TEST_PLAN.md` — test design, §0–§5 (this report executes it).
- Basalt engine profiles `q`/`a`/`s` and measured system metrics (`vram-*.txt`, `ram-*.txt`, `metrics-*.json`).
- All benchmark numbers in §3 are **our own measurements** on the box described in §2, 2026-12-14.

---

## Follow-up (2026-12-16): v0.8.0 retest and consolidation

Two things changed since the 12-14 run: the engine (Basalt v0.7.x → **v0.8.0**) and the
effort-tier question left open in §5. v0.8.0's `/v1/models` reports explicit
`reasoning.supported_efforts: [max, high, low, none]` with `default_effort: high` — which
resolves the 12-14 ambiguity: the "thinking ON" runs were template default = **high**, and
there is no "xhigh" tier in Basalt (that was llama.cpp naming; xhigh-equivalent = **max**).

Swift was retested on v0.8.0, same harness, same 68 problems:

| arm | score | wall | tok/s |
|---|---|---|---|
| Swift @ `high` (default) | 57/68 = 83.8 % | 534 s | 266 |
| Swift @ `max` (xhigh-equiv) | **58/68 = 85.3 %** | 760 s | 376 |
| stock NVFP4 tier `a` (12-14, old engine) | 58/68 = 85.3 % | 1081 s | 256 |
| EXL3-6.08 `q` (12-14) | 61/68 = 89.7 % | — | — |

Per-problem, Swift@max vs the stock tier is 2 discordant each way — a statistical tie — at
~30 % faster wall-clock. The engine upgrade also lifted Swift itself 54 → 58.

**Decision (user, 2026-12-16): consolidate.** Profiles a–d (the stock-NVFP4 tuning variants)
now point at the Swift pack; the stock pack (32 GB) was deleted; prod default = `a` (Swift —
fast/uncensored tier). `q` (EXL3-6.08) remains the switch-to-when-quality-matters seat.

Caveats: single seed on 68 problems (±1 problem = 1.5 pp); the stock-tier baseline is from
the old engine; 262K context (c/d) with Swift is config-validated but not load-tested.

---

*Report generated 2026-12-14, follow-up section added 2026-12-16. No credentials, keys, or personal paths appear in this document.*