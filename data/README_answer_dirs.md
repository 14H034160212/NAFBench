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
