# Answer directories — which run backs which paper table

Several answer dirs look similar. Use the ones below when re-verifying the paper.

## translate-then-solve / WFS (tab:t2s, wfs_big = 44 programs, over-parsed)

| column in tab:t2s | source dir | notes |
|---|---|---|
| **direct WFS** (Qwen 59 / Llama 49 / DeepSeek 62) | `wfs_big_answers/` | **authoritative**, Aug 1 2026 run |
| **+solver** (95 / 74 / 89) + fidelity (44/44, 42/44, 38/44) | `t2s_big_answers/` | |
| verify-scaffold prose (Qwen 59→82, DeepSeek 62→69, Llama 49→62) | `wfs_big_verify_answers/` | |

⚠️ `big_answers/` is a **stale** (Jul 2 2026) run that gives Qwen 59 / Llama 59 / DeepSeek 36 —
do NOT use it for the direct-WFS column. It does contain GPT runs not present in
`wfs_big_answers/`, so it is kept rather than deleted.

## main 120-program set (tab:main, tab:perbin, tab:odd, default-reading)
`production_answers/run1/` over `production_set.json`. Accuracy is **over parsed** answers.

## SFT mitigation (tab:sft, 44 narrative WFS programs = wfs_big.json)

| cell | source | notes |
|---|---|---|
| gemma base (32%) | `local_answers/gemma_base_narr.json` | 14/44, strict `parse_answer`; re-generated 2026-12-30 |
| gemma +SFT (91%) | `local_answers/sft.json` | 40/44, strict `parse_answer` |
| gemma abstract base / +SFT | `local_answers/base_gen.json` / `sft_gen.json` | over `wfs_big_generic.json` (30/44, 28/44) |
| qwen base / +SFT / +DPO | `local_answers/base_qwen.json` / `sft_qwen_s{1,2,3}.json` / `sftdpo_qwen.json` | +SFT = mean of 3 seeds |

⚠️ The original gemma **narrative-base** run was overwritten by a later grid `--tag base`
run (`local_answers/base.json` is now the 222-item grid run). The committed
`gemma_base_narr.json` is a 2026-12-30 re-generation (local gemma-3-4b-it snapshot,
transformers 4.57.6): strict parse = 14/44 (32%, paper value), lenient
`parse_answer_reasoning` = 22/44. The earlier draft's 18/44 (41%) from the lost
original run is not reproducible here.
