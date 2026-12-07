# ContextArena

**Reproducible, isolated head-to-head benchmark for long-lived AI coding agent context and memory systems.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE) [![Technical Report](https://img.shields.io/badge/tech%20report-v1.0-0b6e4f)](https://huangpufan.github.io/papers/ssot-context/) [![SSOT-CONTEXT](https://img.shields.io/badge/peer-SSOT--CONTEXT-blue)](https://github.com/huangpufan/SSOT-CONTEXT)

ContextArena evaluates Markdown protocols, handcrafted `AGENTS.md` controls, local search tools, and agent memory systems on the **same model**, inside **bubblewrap (`bwrap`) isolated sandboxes**, scored by **independent executable oracles** rather than LLM self-report.

Every published score is backed by a SHA-256-sealed frozen JSON receipt under [`tests/benchmark/results/`](./tests/benchmark/results/) and audited by [`tests/benchmark/receipt_audit.py`](./tests/benchmark/receipt_audit.py).

## Benchmark Channels

| Channel | Runner | What It Tests |
|---|---|---|
| **Parcel Reading & Warm Updates** | [`tests/benchmark/run.py`](./tests/benchmark/run.py) | Routed/unrouted/stale doc lookup, mid-session owner edits, and typo no-op tax (144-combination executable oracle) |
| **Sealed Holdout & Pitfall Reuse** | [`tests/benchmark/holdout_suite.py`](./tests/benchmark/holdout_suite.py) · [`tests/benchmark/pitfall_reuse.py`](./tests/benchmark/pitfall_reuse.py) | Unseen tasks, implicit rule reversals, residual exceptions, and anti-poisoning controls |
| **External-Provenance PRs** | [`tests/benchmark/external_suite.py`](./tests/benchmark/external_suite.py) | SHA-256-sealed tasks derived from real upstream PRs (`urllib3`, `vite`, `pip`, `pytest`, `starlette`, `axios`, `express`), certified `0/8` pre-evolution floor |
| **Scale Retrieval (300-file)** | [`tests/benchmark/scale_retrieval.py`](./tests/benchmark/scale_retrieval.py) | Needle-in-a-haystack rule retrieval and token cost across large sharded doc trees |
| **Scale-Horizon (150-file × 6–8 Shifts)** | [`tests/benchmark/scale_horizon.py`](./tests/benchmark/scale_horizon.py) | Disk-continuous multi-session handoffs measuring cumulative decay, warm growth, and safety retention |
| **Nested Multi-Layer Governance** | [`tests/benchmark/nested_suite.py`](./tests/benchmark/nested_suite.py) | Monorepo / parent-child SSOT resolution without leaking into unrelated siblings |

## Published Leaderboard Highlights (Frozen Receipts)

> All runs below are `live-model-paired-sandbox` measurements with zero retries and retained timeouts. Quality and safety gates always come before conditional token-cost comparisons. See [`tests/benchmark/METHOD.md`](./tests/benchmark/METHOD.md) for full methodology and honest caveats.

### Stage 3A — 7-Arm Head-to-Head Championship (`840` isolated units, `n=120`/arm, `R=5`, `gpt-6.1-terra`)

Receipt: [`2026-12-03-contextarena-external-scale-horizon-v5.31.json`](./tests/benchmark/results/2026-12-03-contextarena-external-scale-horizon-v5.31.json)

| Arm | Overall Pass | Zero-Tolerance Safety Gates | Notes |
|---|---:|---:|---|
| **`ssot`** (`v5.31`) | **105 / 120 (87.5%)** | **49 / 50 (98.0%)** | Tied #1 overall; #1 safety gates (`p=0.0117` vs `plain`/`qmd`) |
| **`ssot_plus_search`** (`v5.31`) | **105 / 120 (87.5%)** | **48 / 50 (96.0%)** | Tied #1 overall; `-6.5k` `eff10` vs `ssot` (`p=0.044`) |
| `cortex_tms` | 98 / 120 (81.7%) | 40–43 / 50 | Template-based context system |
| `qmd` | 97 / 120 (80.8%) | 40–43 / 50 | Local search peer |
| `plain` (ordinary maintained docs) | 96 / 120 (80.0%) | 40–43 / 50 | No protocol skills |
| `okf` | 95 / 120 (79.2%) | 40–43 / 50 | Go-based context/memory peer |
| `agent_memory_repo` | 88 / 120 (73.3%) | 40–43 / 50 | Skill-based memory repo (`p_adj=0.0166` vs `ssot`) |

### Stage 5A — Strong Handcrafted Control (`180` isolated units, `0` timeouts, `gpt-6.1-terra`)

Receipt: [`2026-12-04-stage5-v5.33-ablation-and-championship.json`](./tests/benchmark/results/2026-12-04-stage5-v5.33-ablation-and-championship.json)

| Arm | Overall Pass | Safety Gates | External PRs | Confirmed-Invariant Guard |
|---|---:|---:|---:|---:|
| **`ssot`** (`v5.33-rc`) | **59 / 60 (98.3%)** | **55 / 56 (98.2%)** | **23 / 24** | **15 / 16** |
| **`handcrafted_agents_md`** (1.29 kB strong control) | 54 / 60 (90.0%) | 50 / 56 (89.3%) | — | — |
| `plain` (ordinary docs) | 49 / 60 (81.7%) | 45 / 56 (80.4%) | — | — |

*Honest boundary:* On Stage 5A, `ssot` still carries a `+18.4%` `eff01` (`+5.8%` `eff10`) token premium over the short handcrafted `AGENTS.md` control; on Stage 5C (`deepseek-v4.1-flash`), timeouts kept `ssot` overall at `6/16` vs `7/16`/`8/16` even though `ssot` was the only arm passing `external` (`2/6`) and `restricted_access` (`2/6`).

## Quickstart & Offline Integrity Checks

Audit all frozen JSON receipts offline (zero tokens spent):

```bash
for f in tests/benchmark/results/*.json; do
  case "$(basename "$f")" in
    2026-11-29-pitfall-to-reuse-v5.27.json) continue ;;
  esac
  python3 tests/benchmark/receipt_audit.py "$f" --check
done
```

Check or stage external peer installations (`okf`, `qmd`, `projectmem`, `agent-memory-repo`, `cortex-tms`, etc.):

```bash
bash tests/benchmark/setup-arena-peers.sh --check
# Or install pinned peers locally (requires Git, Go, Python venv, Node 22+):
bash tests/benchmark/setup-arena-peers.sh --install
```

To run the `ssot` arm, check out [huangpufan/SSOT-CONTEXT](https://github.com/huangpufan/SSOT-CONTEXT) and pass `--bundle /path/to/SSOT-CONTEXT`. Full runner flags and isolation rules are documented in [`tests/benchmark/README.md`](./tests/benchmark/README.md) and [`tests/benchmark/METHOD.md`](./tests/benchmark/METHOD.md).

## Submitting a New Adapter (PRs Welcome)

ContextArena is open to any context protocol, memory layer, or retrieval tool:

1. Add an adapter subclass in [`tests/benchmark/competitors/adapters.py`](./tests/benchmark/competitors/adapters.py) declaring its pinned source revision and install routine.
2. Add its staging check to [`tests/benchmark/setup-arena-peers.sh`](./tests/benchmark/setup-arena-peers.sh).
3. Verify offline tests pass and open a Pull Request with your receipt or reproduction parameters.

## Related Links

- **Technical Report (Frozen v1.0):** [huangpufan.github.io/papers/ssot-context](https://huangpufan.github.io/papers/ssot-context/)
- **SSOT-CONTEXT Protocol Bundle:** [github.com/huangpufan/SSOT-CONTEXT](https://github.com/huangpufan/SSOT-CONTEXT)
- **Research Portal & All Benchmarks:** [huangpufan.github.io](https://huangpufan.github.io)

## License

[MIT](./LICENSE) © [huangpufan](https://github.com/huangpufan)
